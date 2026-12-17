# Cadence

An online platform where **Instructors** sell **Courses** and **Students** work through them lesson by lesson.

## Language

### People and roles

**Student**:
A **User** who takes a **Course** through an **Enrollment**.
_Avoid_: Learner, buyer

**Purchaser**:
The **User** who paid for a **Purchase**; in a **Team Purchase** they may never become a **Student** themselves.
_Avoid_: Buyer, customer

**Instructor**:
The **User** who owns and teaches a **Course**.
_Avoid_: Author, teacher, owner

**Admin**:
A platform administrator, with authority over every **Course**.
_Avoid_: Using "admin" for a **Team Admin**

**Staff**:
For a given **Course**, its **Instructor** or any **Admin**; **Staff** always have access to it.

### Course structure

**Course**:
A priced unit of teaching by one **Instructor**, made up of **Modules** and listed under a **Category**.
_Avoid_: Product, class

**Draft**:
A **Course** state in which it is visible only to **Staff** and cannot have **Enrollments**.

**Published**:
A **Course** state in which it is listed and open to new **Enrollments**.

**Archived**:
A **Course** state that accepts no new **Enrollments**, while existing **Students** keep their access.

**Category**:
The subject grouping a **Course** is listed under.

**Module**:
An ordered group of **Lessons** within a **Course**.
_Avoid_: Section, chapter

**Lesson**:
The smallest unit of content in a **Course** (video, text, repo link), which may carry a **Quiz**.
_Avoid_: Video

**Curriculum**:
The ordered **Modules** and **Lessons** of a **Course**.

### Learning

**Enrollment**:
A **Student**'s access to a **Course**.
_Avoid_: Enrolment, registration, subscription

**Completed Enrollment**:
An **Enrollment** in which every **Lesson** of the **Course** has **Lesson Progress** of Completed.

**Lesson Progress**:
How far a **Student** is through one **Lesson**: Not Started, In Progress or Completed.

**Quiz**:
A set of **Quiz Questions** attached to a **Lesson**, with a passing score.

**Quiz Question**:
One question in a **Quiz**; the only meaning of "question" in this domain.

**Quiz Attempt**:
One try by a **Student** at a **Quiz**, which either passes or fails.

**Rating**:
A **Student**'s 1–5 star score for a **Course**, at most one per **Student** per **Course**.
_Avoid_: Review

### Discussion

**Comment**:
A top-level post by a **User** in a **Lesson**'s discussion.
_Avoid_: Question

**Reply**:
A response to a **Comment**; replies are one level deep.

**Unanswered Comment**:
A **Comment** by someone who is not **Staff** that no **Staff** member has replied to.
_Avoid_: Unanswered question

### Money

**Purchase**:
A payment for a **Course**, recording the price paid and the **Purchaser**'s country.
_Avoid_: Order, transaction

**PPP Tier**:
The discount level (0%, 30%, 50% or 70%) a country gets under purchasing-power-parity pricing.

**PPP-blocked**:
The state of an **Enrollment** bought at a **PPP Tier** discount and now used from a different country, which loses access.

**Refund Request**:
A **Purchaser**'s request to get their money back for a **Purchase**, which is approved or declined; an approved one ends the **Enrollment**.
_Avoid_: Cancellation, reversal

**Refund Window**:
The 14 days after a **Purchase** during which a **Refund Request** may be made.
_Avoid_: Cancellation window

### Teams

**Team Purchase**:
A **Purchase** of several **Seats** in one **Course**, made on behalf of a group.

**Seat**:
One person's place in a **Team Purchase**, given out as a **Seat Code**.
_Avoid_: Coupon, licence

**Seat Code**:
The code that hands out a **Seat**.
_Avoid_: Coupon code

**Claim**:
To use a **Seat Code**, which gives the person an **Enrollment** without a **Purchase** of their own.
_Avoid_: Redeem

**Team**:
The group formed by a **Team Purchase**: its **Team Admin** and the **Team Members** who have **Claimed** **Seats**.
_Avoid_: Organization, company

**Team Admin**:
The team role held by the **Purchaser** of a **Team Purchase**.
_Avoid_: Admin (on its own)

**Team Member**:
A member of a **Team** who is not its **Team Admin**.
