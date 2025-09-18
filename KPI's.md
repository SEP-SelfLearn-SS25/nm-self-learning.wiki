aiming for the following KPI's:
# KPIs for Students
## Engagement & Activity
- Learning Time Distribution
	- You don’t have real session start/end in `Session` → instead use `EventLog.createdAt`.
	- Group `LESSON_OPEN` … `LESSON_STOP` / `LESSON_COMPLETE` to approximate learning sessions.
	- Distribution: histogram of `createdAt` by hour/day.
- Total Time Spent Learning
	- Reconstruct sessions from event logs:
	    - Same user, consecutive events < 15min apart = one “learning session.”
	    - Duration = last event timestamp − first event timestamp.
	- Sum per user.
- Consistency / Streaks
	- Days where user had ≥1 event (`USER_LOGIN`, `LESSON_OPEN`, etc.).
	- Consecutive-day streak = max continuous run.
## Progress & Outcomes
- Completed Lessons
	- Count `LESSON_COMPLETE` events per user.
- Progress toward Learning Goals
	- Join `LearningGoal` with `CompletedLesson` and/or `LESSON_COMPLETE` events.
	- Progress = completed / required.
- Quiz Success Rate
	- Use `LESSON_QUIZ_SUBMISSION.payload.solved`.
	- KPI = (# solved true) / (total submissions).
## Personal Learning Style
- Learning Strategy Usage
	- Use `LearningStrategy` + `EventLog` connections (if strategies are logged as events).
	- Or join with `LearningDiaryPage`.
- Preferred Location
	- From `LearningLocation` table, not events.
- Reflections in Learning Diary
	- From `LearningDiaryLearnedLessons` or `LearningDiaryPage`.
	- KPI = count of diary entries, maybe sentiment analysis later.
# KPIs for Course Creators

## Engagement
- Active Students per Course
	- Distinct `username` in `EventLog` grouped by `courseId`.
- Drop-off Rate
	- Students with `COURSE_ENROLL` but **no** `COURSE_COMPLETE`.
	- Or: enrolled but never triggered `LESSON_OPEN`.
- Session Patterns
	- From reconstructed sessions (see above).
	- Average session length by course.
### Course Progress & Completion
- Lesson Completion Rate
	- (# `LESSON_COMPLETE` events) / (total lessons in course).
- Course Completion Rate
	- (# students with `COURSE_COMPLETE`) / (# students with `COURSE_ENROLL`).
- Average Time to Completion
	- `COURSE_ENROLL.createdAt` → `COURSE_COMPLETE.createdAt`.
### Assessment & Quality
- Quiz Performance per Lesson    
	- From `LESSON_QUIZ_SUBMISSION`: aggregate `solved` true/false per `resourceId` (lesson).
- Technique Ratings
	- From `TechniqueRating` table, not events.
- Learning Goal Achievement Rate
	- % of students whose `LearningGoal` is matched by completed lessons/courses.
### Content & Resource Use
- Uploaded Assets Usage
	- If asset downloads/views are logged in `EventLog` (custom type?), count per asset.
- Skill Coverage
	- Join `_providedSkills` + `_requiredSkills` with completed lessons/courses.
	- KPI: % of required skills covered by completed items.