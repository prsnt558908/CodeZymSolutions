# Design College Course Booking System for Students in Java

#### Problem Statement
[https://codezym.com/question/488-course-booking-system](https://codezym.com/question/488-course-booking-system)


## Core Idea

This problem is mostly careful bookkeeping. We track three things: **students**, **courses** and **bookings**. Booking and cancelling are each a short list of checks in a fixed order, followed by an update.

No design pattern is needed here. Three small classes (`Student`, `Course`, `Booking`) and one main class `CourseBookingSystem` give the cleanest design.

Chain of Responsibility and State look tempting, but for this problem they only add extra classes. We will see why near the end.

The key trick is to let each object remember its own data. A course remembers who is enrolled in it. A student remembers which courses they hold. Then every check is a quick lookup instead of a full scan.


## Simple Solution: One List for All Bookings

The first idea that comes to mind is to keep students and courses in maps and put every booking into one big list. Every check then loops over that list.

```java
Map<String, Student> students = new HashMap<>();
Map<String, Course> courses = new HashMap<>();
List<Booking> allBookings = new ArrayList<>();

// Does the student already have a confirmed booking for this course?
boolean alreadyBooked(String studentId, String courseId) {
    for (Booking b : allBookings) {
        if (b.studentId.equals(studentId) && b.courseId.equals(courseId)
                && b.status == BookingStatus.CONFIRMED) {
            return true;
        }
    }
    return false;
}

// How many seats of this course are taken?
int seatsTaken(String courseId) {
    int count = 0;
    for (Booking b : allBookings) {
        if (b.courseId.equals(courseId) && b.status == BookingStatus.CONFIRMED) {
            count++;
        }
    }
    return count;
}
```

Similar loops look for a used booking id and count a student's confirmed bookings. `getStudentBookings()` and `getEnrolledStudents()` also loop over the whole list, pick the matching rows and then sort them.


### Problems with this approach

- A single `bookCourse()` call scans the full list up to four times: used booking id, duplicate booking, student limit and free seats.

- The list never shrinks, because cancelled bookings must stay in the history. So every call keeps getting slower.

- Every query scans all bookings and sorts the result again, even when nothing has changed.


## Better Solution: Let Each Object Remember Its Own Data

This fixes all three problems. Checks become quick lookups, and every output is kept sorted as we go.


### Classes and why we need them

**`Booking`** stores `bookingId`, `studentId`, `courseId` and a `status`. The status is a small enum with two values: `CONFIRMED` and `CANCELLED`.

**`Course`** stores its fixed details and a sorted set `enrolledStudentIds`.

- The size of this set is the number of seats taken, so `availableSeats()` is just `capacity - enrolledStudentIds.size()`.
- We do not keep a separate seat counter. The count always comes from the set, so the two can never disagree.
- The set is already sorted, so `getEnrolledStudents()` only copies it.

**`Student`** stores two sets.

- `bookingIds` (sorted set): every booking of this student, cancelled ones included. This is exactly what `getStudentBookings()` returns, already in order.
- `bookedCourseIds` (set): courses where the student has a confirmed booking. This one set answers both `ALREADY_BOOKED` and `COURSE_LIMIT_REACHED`.

**`CourseBookingSystem`** is the single entry point. It keeps `students`, `courses` and `bookings` in hash maps for fast lookup by id. It also keeps a sorted set `sortedCourseIds`, so search results come out in order.

We never remove anything from `bookings`, not even after a cancel. A successful booking id stays used forever, so this map alone answers `BOOKING_ID_EXISTS`. Failed bookings are never added, so their ids stay free.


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

A keyword can match anywhere inside a title, so search has to look at every course anyway. We walk `sortedCourseIds` in order, lowercase both the title and the keyword, and keep the course if the title contains the keyword.

An empty keyword is contained in every string, so it matches every course. Full courses are included as well, they just show `0` available seats.


## Why Not Use a Design Pattern?

**Chain of Responsibility:** the six ordered checks in `bookCourse()` look like a natural chain, where each handler checks one rule and passes the request on.

But the order never changes, each check is one line, and all of them need the same student, course and booking. A chain would turn six `if` statements into six classes plus a shared context object.

Plain checks in order are shorter and easier to follow.

**State:** a booking has only two states and one move, from `CONFIRMED` to `CANCELLED`. The State pattern pays off when an object behaves very differently across many states. Here an enum and one `ALREADY_CANCELLED` check are enough.


## Complexity

`C` is the number of courses, `L` is the title length, `k` is the number of rows returned and `n` is the size of the sorted set being updated.

| Method | Time |
|---|---|
| `registerStudent` | O(1) |
| `addCourse` | O(log C) |
| `bookCourse`, `cancelBooking` | O(log n) |
| `searchCourses` | O(C × L) |
| `getStudentBookings`, `getEnrolledStudents` | O(k) |


## Java Code

```java
import java.util.*;

/**
 * A booking starts as CONFIRMED and can be CANCELLED only once.
 */
enum BookingStatus {
    CONFIRMED,
    CANCELLED
}

/**
 * A student and the bookings made by this student.
 */
class Student {
    String studentId;
    String name;

    // All booking ids of this student, including cancelled ones.
    // Sorted set, so getStudentBookings() needs no extra sorting.
    TreeSet<String> bookingIds = new TreeSet<>();

    // Courses in which this student has a CONFIRMED booking.
    // contains() answers ALREADY_BOOKED and size() answers COURSE_LIMIT_REACHED.
    Set<String> bookedCourseIds = new HashSet<>();

    Student(String studentId, String name) {
        this.studentId = studentId;
        this.name = name;
    }
}

/**
 * A course. Its details never change, only its enrolled students do.
 */
class Course {
    String courseId;
    String title;
    String instructorName;
    int capacity;

    // Students with a CONFIRMED booking in this course, kept sorted.
    // Its size is the number of seats taken.
    TreeSet<String> enrolledStudentIds = new TreeSet<>();

    Course(String courseId, String title, String instructorName, int capacity) {
        this.courseId = courseId;
        this.title = title;
        this.instructorName = instructorName;
        this.capacity = capacity;
    }

    int availableSeats() {
        return capacity - enrolledStudentIds.size();
    }

    boolean isFull() {
        return availableSeats() == 0;
    }

    // "courseId,title,instructorName,capacity,availableSeats"
    String toRow() {
        return courseId + "," + title + "," + instructorName + "," + capacity + "," + availableSeats();
    }
}

/**
 * One seat in one course, booked by one student.
 */
class Booking {
    String bookingId;
    String studentId;
    String courseId;
    BookingStatus status = BookingStatus.CONFIRMED;

    Booking(String bookingId, String studentId, String courseId) {
        this.bookingId = bookingId;
        this.studentId = studentId;
        this.courseId = courseId;
    }

    // "bookingId,studentId,courseId,status"
    String toRow() {
        return bookingId + "," + studentId + "," + courseId + "," + status;
    }
}

public class CourseBookingSystem {
    int maxBookingsPerStudent;

    Map<String, Student> students = new HashMap<>();
    Map<String, Course> courses = new HashMap<>();

    // All course ids in sorted order, so search results come out sorted.
    TreeSet<String> sortedCourseIds = new TreeSet<>();

    // Every successful booking, including cancelled ones.
    // Bookings are never removed, so a used booking id stays used forever.
    Map<String, Booking> bookings = new HashMap<>();

    public CourseBookingSystem(int N) {
        maxBookingsPerStudent = N;
    }

    public boolean registerStudent(String studentId, String name) {
        if (students.containsKey(studentId)) {
            return false;
        }
        students.put(studentId, new Student(studentId, name));
        return true;
    }

    public boolean addCourse(String courseId, String title, String instructorName, int capacity) {
        if (courses.containsKey(courseId)) {
            return false;
        }
        courses.put(courseId, new Course(courseId, title, instructorName, capacity));
        sortedCourseIds.add(courseId);
        return true;
    }

    public List<String> searchCourses(String keyword) {
        String lowerKeyword = keyword.toLowerCase();
        List<String> result = new ArrayList<>();
        for (String courseId : sortedCourseIds) {
            Course course = courses.get(courseId);
            // an empty keyword is contained in every title
            if (course.title.toLowerCase().contains(lowerKeyword)) {
                result.add(course.toRow());
            }
        }
        return result;
    }

    public String bookCourse(String bookingId, String studentId, String courseId) {
        // checks run in the exact order given in the problem
        if (bookings.containsKey(bookingId)) {
            return "BOOKING_ID_EXISTS";
        }
        Student student = students.get(studentId);
        if (student == null) {
            return "STUDENT_NOT_FOUND";
        }
        Course course = courses.get(courseId);
        if (course == null) {
            return "COURSE_NOT_FOUND";
        }
        if (student.bookedCourseIds.contains(courseId)) {
            return "ALREADY_BOOKED";
        }
        if (student.bookedCourseIds.size() >= maxBookingsPerStudent) {
            return "COURSE_LIMIT_REACHED";
        }
        if (course.isFull()) {
            return "COURSE_FULL";
        }

        // all checks passed, only now do we change any data
        bookings.put(bookingId, new Booking(bookingId, studentId, courseId));
        student.bookingIds.add(bookingId);
        student.bookedCourseIds.add(courseId);
        course.enrolledStudentIds.add(studentId);
        return "BOOKED";
    }

    public String cancelBooking(String studentId, String bookingId) {
        Student student = students.get(studentId);
        if (student == null) {
            return "STUDENT_NOT_FOUND";
        }
        Booking booking = bookings.get(bookingId);
        if (booking == null) {
            return "BOOKING_NOT_FOUND";
        }
        if (!booking.studentId.equals(studentId)) {
            return "NOT_BOOKING_OWNER";
        }
        if (booking.status == BookingStatus.CANCELLED) {
            return "ALREADY_CANCELLED";
        }

        // keep the booking in history, but free the seat and the student's slot
        booking.status = BookingStatus.CANCELLED;
        student.bookedCourseIds.remove(booking.courseId);
        courses.get(booking.courseId).enrolledStudentIds.remove(studentId);
        return "CANCELLED";
    }

    public List<String> getStudentBookings(String studentId) {
        List<String> result = new ArrayList<>();
        Student student = students.get(studentId);
        if (student == null) {
            return result;
        }
        for (String bookingId : student.bookingIds) {
            result.add(bookings.get(bookingId).toRow());
        }
        return result;
    }

    public List<String> getEnrolledStudents(String courseId) {
        Course course = courses.get(courseId);
        if (course == null) {
            return new ArrayList<>();
        }
        return new ArrayList<>(course.enrolledStudentIds);
    }
}
```