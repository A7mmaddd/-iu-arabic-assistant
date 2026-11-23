# Class Diagram → Code  |  رسمة الكلاسات ← الكود

This file shows where every class of the class diagram and every use case (UC-01 … UC-16 in the report) is in the code.
Line numbers are for the current version. Private helpers (names starting with `_`) are not listed, as in the class diagram.

## models.py (domain classes)
| Class | Line | Methods (line) |
|---|---|---|
| User | 11 | loginWithGoogle (15), logOut (16) |
| Student (extends User) | 18 | uploadFile (22), requestSummary (26), requestTranslation (27), askTutor (28), askByVoice (35), listenTo (38), requestQuiz (40), takeExam (41) |
| Instructor (extends User) | 43 | uploadFile (47), generateExam (51), reviewQuestion (53), editQuestion (54), deleteQuestion (58), addOwnQuestion (59), publishExam (63), printExam (64), copyExam (65), viewResults (66) |
| ChatMessage | 74 | quotedText (78), thread (81) |
| Page | 91 | attributes only |
| CourseFile | 96 | validate (107), encrypt (108), getPages (109) |
| Summary | 111 | attributes only |
| Translation | 118 | attributes only |
| MCQQuestion | 122 | checkAnswer (126) |
| ExamQuestion (extends MCQQuestion) | 129 | clean (139), edit (149) |
| Quiz | 153 | submitAnswers (157) |
| Exam | 160 | addQuestion (166), removeQuestion (167), publish (168), attemptOf (171), startAttempt (172), submitAttempt (179), mostMissedQuestions (189), exportText (193) |
| ExamAttempt | 210 | recordTabLeave (217) |

## services.py (AI Service layer and authentication)
| Class | Line | Methods (line) |
|---|---|---|
| AuthService | 11 | roleFromId (30), checkProfile (34), domainOk (52), authenticateWithGoogle (63), signIn (79), validateSession (85) |
| AIService «interface» | 87 | processFile (89), summarize (91), translatePart (93), translateSummary (95), answer (97), generateQuiz (99), generateExam (101), verifyQuestion (103) |
| LLMService (extends AIService) | 105 | processFile (193), readScannedPages (220), summarize (276), translatePart (330), translateSummary (334), answer (339), generateQuiz (413), generateExam (419), addArabic (428), bilingualQuestion (442), verifyQuestion (469) |

## scan.py (scanned PDFs, read in the background)
| Class | Line | Methods (line) |
|---|---|---|
| ScanJob | 21 | running (35), status (37), ready (42) |
| Scanner | 47 | needs (53), job (56), status (58), register (62), start (70), prioritize (88), wait (95), ready (106) |

## static/index.html (Presentation layer)
| Class | Line | Methods |
|---|---|---|
| SpeechService «Service» | 943 | speechToText, textToSpeech, stopListening, stopSpeaking (browser Web Speech API, no server or key needed) |

## store.py (Data layer, Firebase / Cloud Firestore)
Not drawn as a class in the class diagram (as the instructor asked); its collections are described in the report, Section 4.1.
Functions used by the routes: profile, save_profile, claim_id, load_pages, save_pages, file_info, user_files, add_user_file,
remove_user_file, chat, add_chat, cached, cache.

## Use cases → routes in app.py → classes
| Use case | Route | Calls (in this order) |
|---|---|---|
| UC-01 Sign Up / Sign In with Google | POST /api/login, POST /api/profile | AuthService.authenticateWithGoogle → (first login) AuthService.checkProfile → roleFromId (9 digits = student, 6 = instructor) → signIn |
| UC-02 Upload Course File | POST /api/files | CourseFile(...) → CourseFile.validate → LLMService.processFile (creates the Page objects, then CourseFile.encrypt) → Scanner.start → LLMService.readScannedPages (only for scanned pages) |
| UC-03 Summarize Content | POST /api/files/&lt;id&gt;/summary (max 15 pages per call) | Scanner.wait → Scanner.ready → saved summary from the database, or LLMService.summarize → Summary |
| UC-04 Translate Summary | POST /api/summaries/&lt;id&gt;/translate | LLMService.translateSummary → Translation |
| UC-05 Translate Selected Part (page range) | POST /api/files/&lt;id&gt;/translate | Scanner.wait → LLMService.translatePart → Translation |
| UC-06 Ask AI Tutor | POST /api/files/&lt;id&gt;/ask | Student.askTutor (or askByVoice) → ChatMessage → LLMService.answer (with ChatMessage.thread when replying); unrelated questions are refused |
| UC-06 Ask by voice / Listen | 🎤 and 🔊 buttons | SpeechService.speechToText → Student.askByVoice; Student.listenTo → SpeechService.textToSpeech |
| UC-07 Take a Quiz | POST /api/files/&lt;id&gt;/quiz, POST /api/quizzes/&lt;id&gt;/submit | LLMService.generateQuiz → Quiz; Quiz.submitAnswers → MCQQuestion.checkAnswer |
| UC-08 Delete a File | DELETE /api/files/&lt;id&gt; | removes the CourseFile from the user's list and deletes their chat for it |
| UC-09 View Guide | Guide button (index.html only) | shows a short note next to every visible button |
| UC-10 Generate Exam Questions | POST /api/files/&lt;id&gt;/exam | Instructor.generateExam → LLMService.generateExam → Exam, ExamQuestion (English exams: LLMService.addArabic) |
| UC-11 Review Exam Questions (edit / delete) | PUT and DELETE /api/exams/&lt;id&gt;/questions/&lt;i&gt; | ExamQuestion.clean → Instructor.editQuestion → ExamQuestion.edit → LLMService.verifyQuestion; Instructor.deleteQuestion → Exam.removeQuestion (409 if the exam is published) |
| UC-12 Add Own Question | POST /api/exams/&lt;id&gt;/questions | ExamQuestion.clean → LLMService.bilingualQuestion (English exams) → Instructor.addOwnQuestion → LLMService.verifyQuestion → Exam.addQuestion |
| UC-13 Publish Exam | POST /api/exams/&lt;id&gt;/publish | Instructor.publishExam → Exam.publish (locks the exam, returns the join code) |
| UC-14 Print / Copy Exam | GET /api/exams/&lt;id&gt;/export | Instructor.printExam or Instructor.copyExam → Exam.exportText |
| UC-15 View Exam Results | GET /api/exams/&lt;id&gt;/results | Instructor.viewResults → ExamAttempt; Exam.mostMissedQuestions; ExamAttempt.tabLeaveCount |
| UC-16 Take Published Exam | POST /api/published/join, …/leave, …/submit | Exam.attemptOf → Exam.startAttempt (exam mode: other features return 423) → ExamAttempt.recordTabLeave → Student.takeExam → Exam.submitAttempt → MCQQuestion.checkAnswer |

## Notes
- Student.uploadFile, Student.requestSummary, Student.requestTranslation, Student.requestQuiz and Instructor.uploadFile are
  operations of the class diagram, but the web routes call CourseFile and LLMService directly for these use cases, because
  both students and instructors use them (see the sequence diagrams for UC-02 and UC-03).
- Verifying a question is a **warning, not a block**: the instructor can still keep and publish it.
- Exam mode is locked on the **server** (423), not only in the page. Leaving the page is **detected and counted**, not prevented.
- Quizzes, exams and attempts are kept in memory; files, summaries, translations, profiles and chats are saved in Firebase.
- Voice input works in Chrome and Edge. Reading aloud works in all modern browsers; Arabic needs an Arabic voice on the device.
