# Metrics & Data Views

This page documents all available **metrics and data views** in the system.

Metrics are organized by persona:

- **Student**
    
- **Author** _(Author = Course Creator)_
    

Each metric represents a pre-aggregated dataset that can be used for dashboards, analytics, Superset and reporting.

---

## Student Metrics

### Total Learning Time

**Description**  
Represents the total time a student has spent learning across all courses.

**Endpoint:** `getStudentMetric_LearningTime`  
**View:** `StudentMetric_LearningTime`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`timeSeconds`|Float|Total learning time (in seconds)|

**Description:**  
Represents the total learning time accumulated across all courses for a student.  
Used to track overall engagement and display total learning time in dashboards and user profiles.

---

### Daily Learning Time

Tracks how much time a student spends learning each day.

**Endpoint:** `getStudentMetric_DailyLearningTime`  
**View:** `StudentMetric_DailyLearningTime`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`day`|DateTime|Date|
|`timeSeconds`|Float|Learning time that day (seconds)|

**Description:**  
Tracks how much time a student spends learning each day.  
Supports daily activity graphs, streak calculations, and monitoring of learning consistency.

---

### Learning Time by Hour

Tracks how much time a student spends learning each individual hour.

**Endpoint:** `getStudentMetric_HourlyLearningTime`  
**View:** `StudentMetric_HourlyLearningTime`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`hour`|DateTime|Hour timestamp|
|`timeSeconds`|Float|Learning time during that hour (seconds)|

**Description:**  
Tracks learning activity at an hourly granularity for a student.  
Helps visualize peak learning times and hourly engagement patterns.

---

### Total Learning Time by Course

Shows total learning time per course aggregated for a student.

**Endpoint:** `getStudentMetric_LearningTimeByCourse`  
**View:** `StudentMetric_LearningTimeByCourse`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`timeSeconds`|Float|Total learning time (seconds)|

**Description:**  
Aggregates total learning time per course for each student.  
Useful to identify which courses receive the most attention from learners.

---

### Daily Learning Time by Course

Tracks daily learning time per course for each student.

**Endpoint:** `getStudentMetric_DailyLearningTimeByCourse`  
**View:** `StudentMetric_DailyLearningTimeByCourse`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`courseId`|String|Course ID|
|`courseTitle`|String?|Optional course title|
|`day`|DateTime|Date|
|`timeSeconds`|Float|Learning time that day for that course (seconds)|

**Description:**  
Tracks daily learning activity per course for students.  
Supports course-level dashboards and daily progress monitoring.

---

### Courses Completed by Subject

Counts the number of courses a student completed inside each subject.

**Endpoint:** `getStudentMetric_CoursesCompletedBySubject`  
**View:** `StudentMetric_CoursesCompletedBySubject`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`subjectId`|String|Subject ID|
|`subjectTitle`|String|Subject title|
|`completedCoursesCount`|Int|How many courses completed in this subject|
|`completedCourses`|String?|Optional list of course IDs or titles|

**Description:**  
Counts completed courses per subject for each student.  
Used to measure progress within subjects and specializations.

---

### Learning Streak

Tracks current and longest learning streaks for each student.

**Endpoint:** `getStudentMetric_LearningStreak`  
**View:** `StudentMetric_LearningStreak`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`longestStreakDays`|Int|Longest streak in days|
|`currentStreakDays`|Int|Current streak in days|

**Description:**  
Tracks the current and longest consecutive learning streaks of a student.  
Enables gamification, motivation, and streak-based engagement reporting.

---

### Average Quiz Accuracy

Aggregated quiz answer performance for a student.

**Endpoint:** `getStudentMetric_AverageQuizAnswers`  
**View:** `StudentMetric_AverageQuizAnswers`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`lessonId`|String|Lesson ID|
|`lessonTitle`|String|Lesson title|
|`wrongAnswers`|Int|Incorrect answers|
|`correctAnswers`|Int|Correct answers|
|`averageAccuracyRate`|Float|Accuracy % (0–100)|

**Description:**  
Aggregates quiz performance per student at the lesson level.  
Provides insights into learning effectiveness and helps highlight areas for improvement.

---

### Average Quiz Accuracy by Hour

Same as above but grouped hourly.

**Endpoint:** `getStudentMetric_HourlyAverageQuizAnswers`  
**View:** `StudentMetric_HourlyAverageQuizAnswers`

|Field|Type|Description|
|---|---|---|
|`userId`|String|Unique user ID|
|`username`|String|Student username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`lessonId`|String|Lesson ID|
|`lessonTitle`|String|Lesson title|
|`hour`|DateTime|Hour timestamp|
|`wrongAnswers`|Int|Incorrect answers|
|`correctAnswers`|Int|Correct answers|
|`averageAccuracyRate`|Float|Accuracy % (0–100)|

**Description:**  
Aggregates quiz performance per student on an hourly basis.  
Supports temporal analysis of quiz engagement and effectiveness patterns.

---

## Author Metrics (Course Creator)

### Average Course Completion Rate (All Courses)

**Endpoint:** `getAuthorMetric_AverageCompletionRate`  
**View:** `AuthorMetric_AverageCompletionRate`

|Field|Type|Description|
|---|---|---|
|`authorId`|String|Unique author ID|
|`authorUsername`|String|Author username|
|`averageCompletionRate`|Float|Average completion rate across all authored courses|

**Description:**  
Shows the average completion rate across all courses authored by an author.  
Used to evaluate overall author effectiveness and portfolio performance.

---

### Average Completion Rate by Subject

**Endpoint:** `getAuthorMetric_AverageSubjectCompletionRate`  
**View:** `AuthorMetric_AverageSubjectCompletionRate`

|Field|Type|Description|
|---|---|---|
|`authorId`|String|Unique author ID|
|`authorUsername`|String|Author username|
|`subjectId`|String|Subject ID|
|`subjectTitle`|String|Subject|
|`totalEnrollments`|Int?|Total enrollments|
|`completedEnrollments`|Int?|Total completions|
|`averageCompletionRate`|Float?|Average completion rate in subject|

**Description:**  
Shows the average course completion rate per subject for each author.  
Helps analyze author performance by subject area and identify areas of strength or improvement.

---

### Average Completion Rate by Course

**Endpoint:** `getAuthorMetric_AverageCourseCompletionRate`  
**View:** `AuthorMetric_AverageCourseCompletionRate`

|Field|Type|Description|
|---|---|---|
|`authorId`|String|Unique author ID|
|`authorUsername`|String|Author username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`totalEnrollments`|Int|Enrollments|
|`completedEnrollments`|Int|Completions|
|`averageCompletionRate`|Float|Completion rate for that course|

**Description:**  
Displays average completion rate for each course authored.  
Supports course-level analysis to improve course design and engagement.

---

### Average Lesson Completion Rate (Per Lesson)

**Endpoint:** `getAuthorMetric_AverageLessonCompletionRate`  
**View:** `AuthorMetric_AverageLessonCompletionRate`

|Field|Type|Description|
|---|---|---|
|`authorId`|String|Unique author ID|
|`authorUsername`|String|Author username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`lessonId`|String|Lesson ID|
|`lessonTitle`|String|Lesson title|
|`usersStarted`|Int|How many users started the lesson|
|`usersFinished`|Int|How many users finished the lesson|
|`averageCompletionRate`|Float|Completion % for that specific lesson|

**Description:**  
Tracks lesson-level completion rates for each author’s course.  
Useful for detailed lesson analytics and identifying bottlenecks or drop-off points.

---

### Average Lesson Completion Rate by Course

**Endpoint:** `getAuthorMetric_AverageLessonCompletionRateByCourse`  
**View:** `AuthorMetric_AverageLessonCompletionRateByCourse`

|Field|Type|Description|
|---|---|---|
|`authorId`|String|Unique author ID|
|`authorUsername`|String|Author username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`numLessons`|Int|Number of lessons|
|`totalLessonsStarted`|Int|Total start events across lessons|
|`totalLessonsFinished`|Int|Total finish events across lessons|
|`averageCourseCompletionRate`|Float|Average course completion rate based on all lessons|

**Description:**  
Aggregates lesson completion rates to compute an average course completion per author.  
Provides a course-level summary metric to monitor overall learner engagement and course effectiveness.