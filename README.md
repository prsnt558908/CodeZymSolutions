This repository contains Java and Python solutions to learn Low Level Design (LLD) / Object Oriented Design (OOD) and prepare for interviews.
You can find all problem statements on https://codezym.com/

**Contents**

- [How to Prepare for Low Level Design Interview Rounds](#how-to-prepare-for-low-level-design-interview-rounds)
- [Top Low Level Design Round Interview Questions Asked in 2026](#top-low-level-design-round-interview-questions-asked-in-2026)

---

# How to Prepare for Low Level Design Interview Rounds

![How to Prepare for Low Level Design Interviews tutorial illustration](https://d3jug84e56mcss.cloudfront.net/blog-images/0/11-2-how-to-prep-for-lld-sm-60-80.jpg)

## Let's answer a few basic questions first:

**Q. Will I have to write code or will UML diagrams be enough?**

ANS: Yes you have to write code/discuss logic for a few functionalities, only drawing UML diagrams or writing names of classes won't be enough.

**Q. I don't have much time. Tell me which are the most important design patterns I should study first?**

ANS: Factory, Strategy, Observer and Singleton.

**Q. But how can I explain such large systems in a 45 minutes interview ? I always run out of time.**

ANS: A vast majority of candidates fail because they are not able to present their solution properly in a limited time frame. Watch this youtube video where I have explained how to take care of this problem: https://www.youtube.com/watch?v=ef99Ejb3B40

**Q. Are questions like LRU cache, Search Autocomplete system also asked in LLD rounds?**

ANS: Yes depending on the interviewer you can either get a pure LLD question like design a parking lot, design food ordering system or you can get a DSA based design question like above. I know you hate this extra prep, but that's what it is. Companies ask these and so you need to prepare for both types. Silver lining is that you already prepared for DSA based design questions while preparing for DS & Algo rounds.

---


> PS: You can ask me any low level design related questions on [r/LowLevelDesign](https://www.reddit.com/r/LowLevelDesign/)
>
> I also take LLD mock interviews. https://topmate.io/prashant_priyadarshi
>


## Lets get started...

In my view, you should first master DS & Algo and only after that you should start your LLD preparation. Because once you have mastered DS & Algo, low level design questions are easy to practice.

## There are two types of low level design interview formats:

1. **75 to 90 minutes of machine Coding:**

   You will be given requirements and method signatures and you have to write code in a editor. In last 10-15 minutes you may have to explain your code to interviewer.

2. **45-60 minutes of face to face discussion:**

   This is the most common format. You have to come up with requirements yourself then discuss class structure and all.

## In any object-oriented design interview, you interviewer is typically looking for three things:

### 1. How you list down requirements, especially core features?

e.g. If your problem statement is “Design a Parking Lot” then your core features will be park() and unpark() methods

if your problem statement is “Design a restaurant food order and rating system like zomato, swiggy, uber eats etc” then your core features will be

- orderFood()
- rateOrder()
- display list of restaurants based on their rating or popularity

Sticking to only the most important features and leaving the rest out is important. If you list unimportant features in requirements sections then you will waste time discussing their implementation and you will not less time for more features discussion. This is a interview

### 2. How you break your problem statement in multiple classes

I always find it easier to start listing entities and their corresponding entity managers(if required) first. e.g. For restaurant food ordering and rating system your entities can be Restaurant, order, FoodItem etc and their corresponding managers will be RestaurantsManager, OrdersManager etc.

### 3. How you use design patterns to solve the core features

The most common design patterns that you will come across in a low level design interview are Strategy, Factory, Singleton and Observer. You should be familiar with their implementation and different use cases where they can be used. We will see some of those use cases in a moment.

`Strategy` `Factory` `Singleton` `Observer`

A fourth topic is also discussed if you have done well in above three steps.

### Handling multi-threading.

There will be discussion on use of locks, synchronization features and thread safe data structures for your design to work correctly in a multi-threaded environment.

## Here are 3 commonly asked LLD interview questions which will cover the above top 4 design patterns you will come across in interviews.

### 1. Design a Parking Lot with multiple floors.

**Problem statement:** https://codezym.com/question/7-design-a-parking-lot

“Design a Parking Lot” is THE most common LLD interview question. In the above problem statement, there can be multiple parking strategies. So you should use strategy design pattern to solve this question.

- **Python tutorial:** https://youtu.be/ZIK44dj56fk
- **Java Tutorial:** https://www.youtube.com/watch?v=fi_IWW1Ay0o

### 2. Design a game of chess

**Problem statement:** https://codezym.com/question/8-design-chess-game

In Low Level Design of chess we use following design patterns

* Factory design pattern: Chess Piece Factory to create different chess piece objects like king, queen, pawn etc
* Strategy pattern: To implement different moves e.g. straight move, diagonal move etc.
* Singleton pattern: To ensure there is a single instance of chess piece factory object.

- **Python Tutorial:** https://youtu.be/VWUuQWxmXYQ
- **Java Tutorial:** https://www.youtube.com/watch?v=6HYvoBv78VU

Now 3 design patterns namely strategy, factory and singleton are covered. Finally let’s cover observer design pattern in our 3rd and last question.

### 3. Design a Food ordering and rating system like Zomato, Swiggy, Uber eats etc.

**Problem statement:** https://codezym.com/question/5-design-food-ordering-system

In any food ordering and rating system, customers can rate the orders. Also there are classes which display list of top restaurants based on their overall average rating or average rating of their individual food items.

Whenever any user rates their order then all these classes need to be updated about it so that they can update both restaurant and corresponding food item ratings and update their lists.

Observer design pattern will be used here to notify observers i.e. classes which manage top restaurants list about changes in common data set that they need to observe, i.e. rating of different orders in this case.

- **Python tutorial:** https://www.youtube.com/watch?v=KGN-pSlMZgg
- **Java Tutorial:** https://youtu.be/v9ehOtY_x7Q

This was all I had to share for now. Thanks for reading. Wish you the best of luck for preparation.

---

# Top Low Level Design Round Interview Questions Asked in 2026

![Top Low Level Design Round Interview Questions Asked in 2026](https://d3jug84e56mcss.cloudfront.net/blog-images/0/19-2-top-lld-questions-2026-sm-60-80.jpg)

Here we are listing the **top low level design questions** that have been asked frequently in low level design interview rounds in 2026. The list includes traditional LLD questions that can be solved using design patterns, as well as DSA-based design questions.

I have built this list using interview experiences that people posted on discussion forums, blogs etc. These questions have been asked in top tech companies like **Amazon, Uber, Flipkart, Walmart**, etc. With each question, I have also listed variants that were discussed.

Low Level Design interviews are all about how you arrange your code so that it is easy to manage, maintain, and extend.


> Let’s get started…

## 1. Design a Parking Lot

**Asked in Companies:** Amazon · Microsoft · Goldman Sachs · Uber · Salesforce

<details>
<summary>See more</summary>

Adobe · Walmart · Flipkart · Swiggy · Thomson Reuters · Health Edge · Arista Networks · Urban Company · Oracle · PayPal · Eightfold AI

</details>

Design Parking Lot should still be the first question in your 2026 LLD list. It continues to appear very frequently in public interview experiences and LLD question databases.

A parking lot can have multiple floors. Its core features will be:

- park and unpark vehicles,
- search parked vehicles by vehicle number,
- count the number of free spots on a given floor for a given vehicle type.

Your entities will include a ParkingLot class, which will contain a list of ParkingFloor(s). ParkingFloor will contain a 2-D array of ParkingSpot(s) arranged in rows and columns.

There can be multiple parking strategies, so we should use the strategy design pattern to solve this question.

- **Practice Link:** https://codezym.com/question/7-design-a-parking-lot
- **Multi-threaded Java version:** https://codezym.com/question/1-design-parking-lot-multithreaded

## 2. Design an In-Memory Cache / LRU / LFU Cache

**Asked in Companies:** Amazon · Salesforce · Google · Goldman Sachs · Adobe

<details>
<summary>See more</summary>

Affirm · Alibaba · Apple · Asana · Baidu · Bloomberg · ByteDance · Cisco · Citadel · Cloudera · Cruise Automation · DoorDash · Dropbox · eBay · Expedia · Facebook · GoDaddy · Groupon · HBO · Intuit · caMorgan · LinkedIn · Lyft · Microsoft · Morgan Stanley · Nutanix · Nvidia · Oracle · Palantir Technologies · PayPal · Pinterest · Roblox · SAP · Snapchat · Splunk · Spotify · Tesla · TripAdvisor · Twilio · Twitch · Twitter · Two Sigma · Uber · Visa · VMware · Walmart Labs · Wish · Yahoo · Yandex · Zenefits · Zillow

</details>

LRU cache and its variants, like LFU cache, cache with TTL, etc., have been asked frequently as well. Almost every company has asked them.

- **LRU Cache:** https://leetcode.com/problems/lru-cache/
- **Least Frequently Used version:** https://leetcode.com/problems/lfu-cache/
- **Cache with Time to Live constraint:** https://codezym.com/question/132-design-time-to-live-cache
- **LRU Cache with TTL:** https://codezym.com/question/165-design-lru-cache-time-constraint
- **Cache with custom eviction policy:** https://codezym.com/question/48-design-in-memory-cache-custom-eviction-policy

## 3. Design a Rate Limiter

**Asked in Companies:** Atlassian · Microsoft · Oracle · Goldman Sachs · Amazon

<details>
<summary>See more</summary>

Google · PayPal · Adobe · Zepto · Walmart · Uber · Salesforce · Zeta · Licious · Quince · Kotak Mahindra Bank

</details>

This question is more of a DSA-based design question and has appeared frequently during low level design rounds.

Implement a RateLimiter class with an isAllowed method. Requests will be made to different resourceIds. Each resourceId will have a strategy associated with it.

There are the following strategies. Assume 1 time unit == 1 second.

1. fixed-window-counter: Fixed Window Counter divides time into fixed blocks, like 1 second, and tracks a request count per block. If the count exceeds the limit, new requests are blocked. It is fast and simple but can allow burst behavior at window boundaries.

2. sliding-window-counter: Sliding Window, log-based, stores timestamps of recent requests and removes those outside the window for each new request. If the number of remaining requests is still within the limit, the request is allowed. Otherwise, it is blocked. It provides accurate rate limiting but requires more memory and processing.

- **Practice Link:** https://codezym.com/question/34-design-rate-limiter

## 4. Design Movie Ticket Booking System like BookMyShow

**Asked in Companies:** Salesforce · Microsoft · Uber · Amazon · Swiggy

<details>
<summary>See more</summary>

Quince · PayPal · Eightfold AI

</details>

Write code for the low level design of a movie ticket booking system like BookMyShow.

The system has cinemas located in different cities. Each cinema will have multiple screens, and users can book one or more seats for a given movie show.

The system should be able to add new cinemas and movie shows in those cinemas.

Users should be able to list all cinemas in their city that are displaying a particular movie.

For a given cinema, users should also be able to list all shows that are displaying a particular movie.

- **Practice Link:** https://codezym.com/question/10-design-movie-ticket-booking-system

## 5. Design Expense Sharing App like Splitwise

**Asked in Companies:** Salesforce · Quince · Flipkart · Licious · Tekion

<details>
<summary>See more</summary>

Nykaa · Razorpay · Swiggy · Flexport · Groww · Meesho · Goldman Sachs · Amazon

</details>

Design a lightweight expense-sharing system that tracks how much each person owes or is owed after group expenses are split evenly among participants. The system maintains net balances and exposes operations to add users, record expenses, and list simplified debtor-to-creditor balances.

- **Practice Link:** https://codezym.com/question/12-design-splitwise-expense-sharing-app

## 6. Design Elevator Management System

**Asked in Companies:** Microsoft · Adobe · Oracle · Amazon · Salesforce

<details>
<summary>See more</summary>

MakeMyTrip · Alteryx · Tekion · PayPal · Remitly · Quince · Indihood · Coupa

</details>

Microsoft especially frequently asks elevator-based questions.

We are talking about a smart elevator system found in large office buildings. This is actually a difficult question. Its core features are:

- track the state of lifts, i.e., the floor the lift is at, move direction, number of passengers, and existing and future requests,
- assign a lift optimally to a user who is on a given floor and wants to go to a destination floor.

A lift in an elevator system can be in one of three states: Moving Up, Moving Down, and Idle.

In each state, it will behave differently while taking decisions like whether to stop on a floor, add a new request or not, etc.

We will use the state design pattern to solve this problem.

- **Elevator Management System - Single Lift:** https://codezym.com/question/24-design-elevator-management-system-single-lift
- **Simple Elevator System - Multiple Lifts:** https://codezym.com/question/11-design-simple-elevator-system-multiple-lifts
- **Elevator System - Request Feasibility Single Lift:** https://codezym.com/question/23-elevator-system-request-feasibility-single-lift

## 7. Design Publish Subscribe System / Messaging Queue / Notification System

**Asked in Companies:** Uber · Goldman Sachs · Walmart · Eightfold AI · InMobi

<details>
<summary>See more</summary>

PhonePe · PayPal · Vimeo

</details>

These questions use the observer design pattern in their solution.

- **Single-Queue Publish Subscribe System:** https://codezym.com/question/33-design-single-queue-publish-subscribe-system
- **Notification System:** https://codezym.com/question/133-design-notification-system
- **Kafka-like Message Streaming Service with Multiple Topics:** https://codezym.com/question/72-design-kafka-like-message-streaming-service
- **Order Notification System:** https://codezym.com/question/94-design-order-notification-system

## 8. Design HashMap

**Asked in Companies:** PayPal · Walmart · Flipkart · Uber · Goldman Sachs

<details>
<summary>See more</summary>

Microsoft · Amazon · Agoda · MakeMyTrip · Swiggy · Wayfair · Atlassian · PhonePe · Arista Networks · Salesforce · Razorpay

</details>

- **Practice Link:** https://codezym.com/question/43-design-custom-hashmap

## 9. Design Game of Chess

**Asked in Companies:** Microsoft · Salesforce · Adobe · Amazon · Wells Fargo

<details>
<summary>See more</summary>

Moonfrog Labs · WebEngage · Quince · Flexport

</details>

- **Practice Link:** https://codezym.com/question/8-design-chess-game

## 10. Design Meeting Scheduler / Calendar

**Asked in Companies:** Uber · Salesforce

- **Meeting Room Reservation System:** https://codezym.com/question/29-design-meeting-room-reservation-system
- **Meeting Room Scheduler - List Bookings:** https://codezym.com/question/44-design-meeting-room-scheduler-list-bookings
- **Meeting Room Scheduler for Recurrent Meetings:** https://codezym.com/question/45-design-meeting-room-scheduler-recurrent-meetings

## 11. Design Food Delivery System like Zomato / Uber Eats

**Asked in Companies:** Uber · Flipkart · ClearTax · Walmart · Wayfair

<details>
<summary>See more</summary>

Zepto · Cleartrip

</details>

- **Practice Link:** https://codezym.com/question/5-design-food-ordering-system
- **Food Order Management System using Commands:** https://codezym.com/question/74-design-food-order-management-system-commands

## 12. Design File System

**Asked in Companies:** Amazon · Uber · Airbnb

- **File System:** https://codezym.com/question/11166
- **File System cd with '\*':** https://codezym.com/question/30-design-file-system-cd-with-star
- **File System with File Operations:** https://codezym.com/question/10588
- **Unix "find" Command for File Search:** https://codezym.com/question/14-design-unix-find-command-file-search

## 13. Design Leaderboard System

**Asked in Companies:** Uber · Microsoft · Wayfair · Meesho · Atlassian

- **Leaderboard for Fantasy Teams:** https://codezym.com/question/31-design-leaderboard-fantasy-teams
- **Customer Support Agent Rating Leaderboard:** https://codezym.com/question/35-design-customer-support-agent-rating-leaderboard

## 14. Design a Text Editor

**Asked in Companies:** Microsoft · Qualcomm · Amazon · Uber · PayPal

- **Text Editor / Word Processor like Microsoft Word:** https://codezym.com/question/9-design-text-editor-word-processor
- **Text Editor with Undo & Redo:** https://codezym.com/question/27-design-text-editor-undo-redo
- **Text Editor with Cursor Operations:** https://codezym.com/question/40-design-text-editor-cursor-operations
- **Text Editor with Cursor Operations and Basic Editing:** https://codezym.com/question/39-design-text-editor-with-cursor-edit

## 15. Design Library Management System

**Asked in Companies:** Flipkart · Cleartrip · Amazon · Walmart · Swiggy

<details>
<summary>See more</summary>

Zeta

</details>

- **Practice Link:** https://codezym.com/question/81-design-library-management-system

## 16. Design Tic Tac Toe Game

**Asked in Companies:** Google · Amazon DSA · Apple · Microsoft · Uber

<details>
<summary>See more</summary>

Meta · DoorDash

</details>

- **Practice Link:** https://codezym.com/question/192-design-tic-tac-toe-game

## 17. Design Google-like Search Autocomplete System

**Asked in Companies:** Amazon DSA · Google · Microsoft · Meta · Apple

<details>
<summary>See more</summary>

Uber

</details>

- **Practice Link:** https://codezym.com/question/183-design-google-search-autocomplete

## 18. Design Snake and Ladder Game

**Asked in Companies:** Goldman Sachs · Amazon · Microsoft · Flipkart · Tekion

<details>
<summary>See more</summary>

Oracle · Salesforce

</details>

- **Practice Link:** https://codezym.com/question/130-design-snake-and-ladder-game

## 19. Design Snake Game With Food And Score

**Asked in Companies:** Amazon DSA · Google · Meta · Salesforce · Uber

<details>
<summary>See more</summary>

Atlassian

</details>

- **Practice Link:** https://codezym.com/question/202-design-snake-game-food-score

## 20. Design Hit Counter

**Asked in Companies:** Amazon · Adobe · Atlassian · Salesforce · Visa

<details>
<summary>See more</summary>

Microsoft · Apple · Uber · Oracle

</details>

- **Practice Link:** https://codezym.com/question/10362
- **Multi-Threaded version:** https://codezym.com/question/6-design-hit-counter-multithreaded

Thanks for reading. Wish you the best of luck with your interview prep. 

--- 

<p align="center">
  <i>If you found this repo helpful, please give it a star and share it with others!</i>
</p>