# 📊 Metrics Overview

This page documents all available **metrics and data views** in the system.  
Each metric represents a pre-aggregated dataset that can be used for dashboards, reports, and analytics.

The metrics are organized by **persona**:

- 🧑‍🎓 **Student** — focuses on learning activity, engagement, and quiz performance.
    
- 🧑‍🏫 **Course Creator** — focuses on course completion rates and author performance.
    

---

## 🧑‍🎓 Student Metrics

These metrics describe how students interact with learning content — including time spent, quiz performance, and progress across courses and subjects.

---

### **TotalLearningTime**

**Description:**  
Represents the **total time** a student has spent learning across _all_ courses.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique record ID|
|`username`|String|Student’s username|
|`totalTimeSeconds`|Float|Total learning time (in seconds)|

**Use case:**  
Used in dashboards and user profiles to display total learning time.

---

### **DailyLearningTime**

**Description:**  
Tracks **how much time** a student spends learning each day.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`username`|String|Student’s username|
|`day`|DateTime|Date of learning activity|
|`totalTimeSeconds`|Float|Total learning time (seconds) for that day|

**Use case:**  
Supports daily activity graphs and streak calculations.

---

### **DailyLearningTimeByCourse**

**Description:**  
Tracks **daily learning time per course** per student.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`username`|String|Student’s username|
|`courseId`|String|Course ID|
|`courseTitle`|String (optional)|Course title|
|`day`|DateTime|Date of activity|
|`totalTimeSeconds`|Float|Learning time for that course (seconds)|

**Use case:**  
Used for detailed course-level activity dashboards and progress tracking.

---

### **TotalLearningTimeByCourse**

**Description:**  
Shows **total learning time per course per student**, aggregated over all time.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`username`|String|Student’s username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`totalTimeSeconds`|Float|Total learning time (seconds)|

**Use case:**  
Helps identify which courses students engage with most.

---

### **LearningStreak**

**Description:**  
Tracks a student’s **consecutive learning days** (streaks).

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`username`|String|Student’s username|
|`longestStreakDays`|Int|Longest learning streak in days|
|`currentStreakDays`|Int|Current ongoing streak in days|

**Use case:**  
Gamification and motivation via learning streaks and badges.

---

### **DailyQuizStats**

**Description:**  
Aggregates **quiz performance per day** for each student.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`username`|String|Student’s username|
|`day`|DateTime|Date of quiz participation|
|`totalAnswers`|Int|Total number of questions answered|
|`correctAnswers`|Int|Correct answers|
|`incorrectAnswers`|Int|Incorrect answers|
|`accuracyPercent`|Float|Accuracy percentage (0–100%)|

**Use case:**  
Used for quiz analytics, performance dashboards, and progress feedback.

---

### **CoursesCompletedBySubject**

**Description:**  
Counts the **number of courses completed** by a student within each subject area.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`username`|String|Student’s username|
|`subjectId`|String|Subject identifier|
|`subject_title`|String|Subject title|
|`total_completed_courses`|Int|Total completed courses in this subject|
|`completed_courses`|String (optional)|List of completed course IDs or titles|

**Use case:**  
Displays progress within a subject or specialization.

---

## 🧑‍🏫 Course Creator Metrics

These metrics provide insight into **course performance**, **student engagement**, and **completion behavior** across courses and subjects.

---

### **AverageCompletionRateByAuthorByCourse**

**Description:**  
Shows the **average course completion rate** per author _for each course_.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`authorUsername`|String|Course creator’s username|
|`courseId`|String|Course ID|
|`courseTitle`|String|Course title|
|`totalEnrollments`|Int|Total number of enrolled students|
|`completedEnrollments`|Int|Number of students who completed the course|
|`completionRatePercent`|Float|Completion rate (0–100%)|

**Use case:**  
Identifies strong and weak courses; useful for improving course design and engagement.

---

### **AverageCompletionRateByAuthor**

**Description:**  
Shows the **average completion rate across all courses** created by an author.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`authorUsername`|String|Course creator’s username|
|`averageCompletionPercent`|Float|Average completion rate (0–100%) across all their courses|

**Use case:**  
Overall performance metric for a creator’s portfolio.

---

### **AverageCompletionRateByAuthorBySubject**

**Description:**  
Shows **average completion rates grouped by subject** for each course creator.

|Field|Type|Description|
|---|---|---|
|`id`|String|Unique ID|
|`authorUsername`|String|Course creator’s username|
|`subjectId`|String|Subject identifier|
|`subjectTitle`|String|Subject title|
|`totalCourses`|Int|Number of courses by the author in that subject|
|`totalEnrollments`|Int (optional)|Total number of enrollments|
|`completedEnrollments`|Int (optional)|Completed enrollments|
|`completionRatePercent`|Float (optional)|Average completion rate (0–100%)|

**Use case:**  
Analyzes author performance by subject area to highlight expertise and course effectiveness.

---

## 🧾 Summary

|Persona|Metrics|Focus|
|---|---|---|
|🧑‍🎓 **Student**|TotalLearningTime, DailyLearningTime, DailyLearningTimeByCourse, TotalLearningTimeByCourse, LearningStreak, DailyQuizStats, CoursesCompletedBySubject|Engagement, learning time, quiz performance|
|🧑‍🏫 **Course Creator**|AverageCompletionRateByAuthorByCourse, AverageCompletionRateByAuthor, AverageCompletionRateByAuthorBySubject|Course quality, completion rates, author effectiveness|