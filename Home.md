# 📘 Knowledge Sharing Tech Community – Wiki Home

Welcome to the official **Wiki** for the **Knowledge Sharing Tech Community – DBMS Project**. This project is a relational database system designed to support a collaborative platform where users can:

* Share technical knowledge
* Join discussions
* Participate in events
* Offer and receive mentorship
* Work in collaborations
* Report inappropriate content

---

## 📂 Wiki Sections

* \[\[Home]] – You are here
* \[\[ER Diagram]] – Visual schema overview
* \[\[Database Schema]] – Table structure and relationships
* \[\[Query Library]] – Important SQL queries (nested, joins, etc.)
* \[\[Project Report]] – Final project report in PDF

---

## 🔗 GitHub Repository

➡️ [[Visit the Project Repo](https://github.com/VignanNallani/KNOWLEDGE-SHARING-TECH-COMMUNITY)](https://github.com/VignanNallani/KNOWLEDGE-SHARING-TECH-COMMUNITY)

## 📄 License

MIT License

## 👨‍💻 Author

**Vignan Naidu Nallani**

---

# 🧩 ER Diagram

![ER Diagram](https://github.com/VignanNallani/KNOWLEDGE-SHARING-TECH-COMMUNITY/raw/main/images/ER_Diagram.png)

This ER Diagram illustrates how core entities like `Users`, `Posts`, `Skills`, `Events`, `Mentorship`, and `Collaborations` are connected.

Key points:

* Relationships are normalized
* Foreign keys clearly map interactions
* Designed for scalability & clarity

---

# 🗃️ Database Schema (Tables)

### 1. `Users`

Stores user account info: username, email, password

### 2. `Skills` and `UserSkills`

Handles skill tagging per user (many-to-many)

### 3. `Posts`, `Comments`, and `Likes`

Supports posts with nested interaction

### 4. `Tags` and `PostTags`

Adds topics to posts using tagging (many-to-many)

### 5. `Events` and `EventParticipants`

Manages community-led events and registrations

### 6. `Mentorship`

Links mentors and mentees with start date

### 7. `Collaborations`

Tracks user teams collaborating on topics

### 8. `Reports`

Moderation system – users report content/issues

---

# 🔍 Query Library

### ✅ Users & Skills

* View all users with their top 3 skills

### 📢 Posts & Comments

* Fetch most commented post
* Nested query to show posts without likes

### 🔄 Mentorship & Collaboration

* Join mentee name with mentor name
* Find ongoing collaborations

### 📅 Events

* Show upcoming events with participants

### 🚨 Reports

* Flagged posts in last 7 days

```sql
-- Top 5 most liked posts with author
SELECT p.post_id, p.title, u.username, COUNT(l.like_id) AS like_count
FROM Posts p
JOIN Users u ON p.user_id = u.user_id
LEFT JOIN Likes l ON p.post_id = l.post_id
GROUP BY p.post_id, u.username
ORDER BY like_count DESC
LIMIT 5;
```

---

# 🧾 Project Report

> 📄 View the full DBMS project report:
> [[Download PDF](https://github.com/VignanNallani/KNOWLEDGE-SHARING-TECH-COMMUNITY/blob/main/reports/Final_DBMS_Report_Knowledge_Sharing_Community.pdf)](https://github.com/VignanNallani/KNOWLEDGE-SHARING-TECH-COMMUNITY/blob/main/reports/Final_DBMS_Report_Knowledge_Sharing_Community.pdf)

Includes:

* Abstract
* ERD explanation
* Use-case flows
* SQL structure
* Sample queries
* Conclusions & future work

THIS IS A PROJECT WHERE USERS CAN POST AND ANSWER QUERIES
This platform allows users to post questions, share answers, and grow through technical discussions.
