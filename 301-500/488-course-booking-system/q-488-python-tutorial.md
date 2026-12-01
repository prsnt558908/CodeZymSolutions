# Design College Course Booking System for Students in Python

#### Problem Statement
[https://codezym.com/question/488-course-booking-system](https://codezym.com/question/488-course-booking-system)


## Core Idea

This problem is mostly careful bookkeeping. We track three things: **students**, **courses** and **bookings**. Booking and cancelling are each a short list of checks in a fixed order, followed by an update.

No design pattern is needed here. Three small classes (`Student`, `Course`, `Booking`) and one main class `CourseBookingSystem` give the cleanest design.

Chain of Responsibility and State look tempting, but for this problem they only add extra classes. We will see why near the end.

The key trick is to let each object remember its own data. A course remembers who is enrolled in it. A student remembers which courses they hold. Then every check is a quick lookup instead of a full scan.


## Simple Solution: One List for All Bookings

The first idea that comes to mind is to keep students and courses in dictionaries and put every booking into one big list. Every check then loops over that list.

```python
self.students = {}     # studentId -> Student
self.courses = {}      # courseId -> Course
self.allBookings = []  # every booking ever made

# Does the student already have a confirmed booking for this course?
def alreadyBooked(self, studentId: str, courseId: str) -> bool:
    for b in self.allBookings:
        if (b.studentId == studentId and b.courseId == courseId
                and b.status == BookingStatus.CONFIRMED):
            return True
    return False

# How many seats of this course are taken?
def seatsTaken(self, courseId: str) -> int:
    count = 0
    for b in self.allBookings:
        if b.courseId == courseId and b.status == BookingStatus.CONFIRMED:
            count += 1
    return count
```

Similar loops look for a used booking id and count a student's confirmed bookings. `getStudentBookings()` and `getEnrolledStudents()` also loop over the whole list, pick the matching rows and then sort them.


### Problems with this approach

- A single `bookCourse()` call scans the full list up to four times: used booking id, duplicate booking, student limit and free seats.

- The list never shrinks, because cancelled bookings must stay in the history. So every call keeps getting slower.

- Every query scans the bookings of all students just to pick out a few rows.


## Better Solution: Let Each Object Remember Its Own Data

This fixes all three problems. Checks become quick lookups, and `getStudentBookings()` and `getEnrolledStudents()` only touch the rows they return.

Python has no built-in sorted set. So we use plain sets and sort only the rows a query returns.


### Classes and why we need them

**`Booking`** stores `bookingId`, `studentId`, `courseId` and a `status`. The status is a small `Enum` with two values: `CONFIRMED` and `CANCELLED`.

**`Course`** stores its fixed details and a set `enrolledStudentIds`.

- The size of this set is the number of seats taken, so `availableSeats()` is just `capacity - len(enrolledStudentIds)`.
- We do not keep a separate seat counter. The count always comes from the set, so the two can never disagree.
- `getEnrolledStudents()` sorts only this one course's students.

**`Student`** stores two sets.

- `bookingIds`: every booking of this student, cancelled ones included. This is exactly what `getStudentBookings()` returns, after sorting.
- `bookedCourseIds`: courses where the student has a confirmed booking. This one set answers both `ALREADY_BOOKED` and `COURSE_LIMIT_REACHED`.

**`CourseBookingSystem`** is the single entry point. It keeps `students`, `courses` and `bookings` in dictionaries for fast lookup by id.

We never remove anything from `bookings`, not even after a cancel. A successful booking id stays used forever, so this dictionary alone answers `BOOKING_ID_EXISTS`. Failed bookings are never added, so their ids stay free.


### Booking a course

Run the checks in the exact order given in the problem and return at the first failure.

| Order | Check | Result |
|---|---|---|
| 1 | booking id is already in `bookings` | `BOOKING_ID_EXISTS` |
| 2 | student is not registered | `STUDENT_NOT_FOUND` |
| 3 | course does not exist | `COURSE_NOT_FOUND` |
| 4 | `bookedCourseIds` contains this course | `ALREADY_BOOKED` |
| 5 | `bookedCourseIds` already has `N` courses | `COURSE_LIMIT_REACHED` |
| 6 | `availableSeats()` is `0` | `COURSE_FULL` |

Only after all six checks pass do we change anything. We create the booking and update four places: `bookings`, `student.bookingIds`, `student.bookedCourseIds` and `course.enrolledStudentIds`.

Because every check runs before the first change, a failed call never leaves half-done updates behind.


### Cancelling a booking

Same idea. First come the four checks in order: `STUDENT_NOT_FOUND`, `BOOKING_NOT_FOUND`, `NOT_BOOKING_OWNER`, `ALREADY_CANCELLED`.

Then we set the status to `CANCELLED` and leave the booking where it is. We remove the course from `student.bookedCourseIds` and the student from `course.enrolledStudentIds`.

These two removals free the seat and one place in the student's limit. The student can now book the same course again with a new booking id.


### Searching courses

A keyword can match anywhere inside a title, so search has to look at every course anyway. We lowercase both the title and the keyword, keep the course if the title contains the keyword, and finally sort the matches by `courseId`.

An empty keyword is contained in every string, so it matches every course. Full courses are included as well, they just show `0` available seats.


## Why Not Use a Design Pattern?

**Chain of Responsibility:** the six ordered checks in `bookCourse()` look like a natural chain, where each handler checks one rule and passes the request on.

But the order never changes, each check is one line, and all of them need the same student, course and booking. A chain would turn six `if` statements into six classes plus a shared context object.

Plain checks in order are shorter and easier to follow.

**State:** a booking has only two states and one move, from `CONFIRMED` to `CANCELLED`. The State pattern pays off when an object behaves very differently across many states. Here an `Enum` and one `ALREADY_CANCELLED` check are enough.


## Complexity

`C` is the number of courses, `L` is the title length, `m` is the number of matching courses and `k` is the number of rows returned.

| Method | Time |
|---|---|
| `registerStudent`, `addCourse` | O(1) |
| `bookCourse`, `cancelBooking` | O(1) |
| `searchCourses` | O(C × L + m log m) |
| `getStudentBookings`, `getEnrolledStudents` | O(k log k) |


## Python Code

```python
from enum import Enum
from typing import List


class BookingStatus(Enum):
    """A booking starts as CONFIRMED and can be CANCELLED only once."""
    CONFIRMED = "CONFIRMED"
    CANCELLED = "CANCELLED"


class Student:
    """A student and the bookings made by this student."""

    def __init__(self, studentId: str, name: str):
        self.studentId = studentId
        self.name = name
        # All booking ids of this student, including cancelled ones.
        self.bookingIds = set()
        # Courses in which this student has a CONFIRMED booking.
        # "in" answers ALREADY_BOOKED and len() answers COURSE_LIMIT_REACHED.
        self.bookedCourseIds = set()


class Course:
    """A course. Its details never change, only its enrolled students do."""

    def __init__(self, courseId: str, title: str, instructorName: str, capacity: int):
        self.courseId = courseId
        self.title = title
        self.instructorName = instructorName
        self.capacity = capacity
        # Students with a CONFIRMED booking in this course.
        # Its size is the number of seats taken.
        self.enrolledStudentIds = set()

    def availableSeats(self) -> int:
        return self.capacity - len(self.enrolledStudentIds)

    def isFull(self) -> bool:
        return self.availableSeats() == 0

    def toRow(self) -> str:
        # "courseId,title,instructorName,capacity,availableSeats"
        return f"{self.courseId},{self.title},{self.instructorName},{self.capacity},{self.availableSeats()}"


class Booking:
    """One seat in one course, booked by one student."""

    def __init__(self, bookingId: str, studentId: str, courseId: str):
        self.bookingId = bookingId
        self.studentId = studentId
        self.courseId = courseId
        self.status = BookingStatus.CONFIRMED

    def toRow(self) -> str:
        # "bookingId,studentId,courseId,status"
        return f"{self.bookingId},{self.studentId},{self.courseId},{self.status.value}"


class CourseBookingSystem:
    def __init__(self, N: int):
        self.maxBookingsPerStudent = N
        self.students = {}  # studentId -> Student
        self.courses = {}   # courseId -> Course
        # Every successful booking, including cancelled ones.
        # Bookings are never removed, so a used booking id stays used forever.
        self.bookings = {}  # bookingId -> Booking

    def registerStudent(self, studentId: str, name: str) -> bool:
        if studentId in self.students:
            return False
        self.students[studentId] = Student(studentId, name)
        return True

    def addCourse(self, courseId: str, title: str, instructorName: str, capacity: int) -> bool:
        if courseId in self.courses:
            return False
        self.courses[courseId] = Course(courseId, title, instructorName, capacity)
        return True

    def searchCourses(self, keyword: str) -> List[str]:
        lowerKeyword = keyword.lower()
        # an empty keyword is contained in every title
        matches = [course for course in self.courses.values()
                   if lowerKeyword in course.title.lower()]
        # sort only the matching courses
        matches.sort(key=lambda course: course.courseId)
        return [course.toRow() for course in matches]

    def bookCourse(self, bookingId: str, studentId: str, courseId: str) -> str:
        # checks run in the exact order given in the problem
        if bookingId in self.bookings:
            return "BOOKING_ID_EXISTS"
        student = self.students.get(studentId)
        if student is None:
            return "STUDENT_NOT_FOUND"
        course = self.courses.get(courseId)
        if course is None:
            return "COURSE_NOT_FOUND"
        if courseId in student.bookedCourseIds:
            return "ALREADY_BOOKED"
        if len(student.bookedCourseIds) >= self.maxBookingsPerStudent:
            return "COURSE_LIMIT_REACHED"
        if course.isFull():
            return "COURSE_FULL"

        # all checks passed, only now do we change any data
        self.bookings[bookingId] = Booking(bookingId, studentId, courseId)
        student.bookingIds.add(bookingId)
        student.bookedCourseIds.add(courseId)
        course.enrolledStudentIds.add(studentId)
        return "BOOKED"

    def cancelBooking(self, studentId: str, bookingId: str) -> str:
        student = self.students.get(studentId)
        if student is None:
            return "STUDENT_NOT_FOUND"
        booking = self.bookings.get(bookingId)
        if booking is None:
            return "BOOKING_NOT_FOUND"
        if booking.studentId != studentId:
            return "NOT_BOOKING_OWNER"
        if booking.status == BookingStatus.CANCELLED:
            return "ALREADY_CANCELLED"

        # keep the booking in history, but free the seat and the student's slot
        booking.status = BookingStatus.CANCELLED
        student.bookedCourseIds.remove(booking.courseId)
        self.courses[booking.courseId].enrolledStudentIds.remove(studentId)
        return "CANCELLED"

    def getStudentBookings(self, studentId: str) -> List[str]:
        student = self.students.get(studentId)
        if student is None:
            return []
        # sort only this student's own bookings
        return [self.bookings[bookingId].toRow() for bookingId in sorted(student.bookingIds)]

    def getEnrolledStudents(self, courseId: str) -> List[str]:
        course = self.courses.get(courseId)
        if course is None:
            return []
        return sorted(course.enrolledStudentIds)
```