# From design to delivery: launching a course

[Français](Lancer-une-formation) · **English**

**Watch in French** · [See why each cohort keeps its own course version](https://john7440.github.io/refuge-lms-showcase/#episode-06) · [All episodes](https://github.com/john7440/refuge-lms-showcase/wiki/Code-trails)

An organisation prepares a web development introduction. It wants to start the first cohort now and refine the exercises from feedback, without changing what that cohort actually received.

[Publish a learning path](#1-publish-a-learning-path) · [Plan the session](#2-open-and-plan-the-session) · [Track attendance](#3-track-attendance-and-progress) · [Prepare the next cohort](#4-prepare-the-next-cohort)

## 1. Publish a learning path

The team assembles modules and activities in a draft and publishes V1 when it is ready. The organisation workspace brings paths and sessions together.

![Demo organisation with access to paths and sessions](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/05-organisation.png)

## 2. Open and plan the session

An authorised administrator creates a session on behalf of the organisation using published V1. The session keeps a copy of the content and the version reference. The team schedules activities in the calendar. Session records can evolve without changing the source version.

![Demo session calendar with three scheduled activities](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/07-calendar.jpg)

*The two screenshots show real interfaces with demo data. They illustrate separate steps, not the same session.*

## 3. Track attendance and progress

The cohort attends an HTML workshop. Learner Camille sees the workshop and the deadline to confirm her own attendance.

![Attendance confirmation for the HTML workshop, with deadline and confirmation button](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/10-learner-attendance.png)

The trainer sees both attendance recorded by staff and learner confirmation. Camille attended but has not confirmed, Noé has confirmed, and Lina’s attendance still needs recording.

![Trainer’s attendance sheet for the same workshop](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/11-trainer-attendance.png)

### Use the session conversation

Alex announces that the 9 a.m. workshop is moving to room B12; Camille acknowledges the change. Authorised participants can open the same thread from the session or from their inbox.

![Alex announces the B12 room change and Camille acknowledges it](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/14-session-conversation.png)

### Keep a follow-up record

Camille records what she can do and what she wants to practise. Alex notes that Camille can structure the page and suggests building a form with clear labels and testing it with the keyboard. Her self-assessment and staff observations remain separate contributions in the same follow-up period.

![Camille’s self-assessment and Alex’s observations for November 3 to 7](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/19-follow-up-booklet.png)

### Check a specific skill

Camille takes a short assessment on accessible forms, chooses the behaviours that help keyboard and screen-reader users, then submits.

![Camille selects a label for each field and visible keyboard focus](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/20-assessment-answers.png)

Refuge LMS calculates the score. In this example, the review shows her choices and which were correct. The assessment measures a specific skill; Alex’s personalised advice remains in the booklet.

![Results for the same attempt, with a score of two out of two](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/21-assessment-review.png)

## 4. Prepare the next cohort

Camille rates the HTML workshop and requests more time for keyboard testing. In this non-individualised feedback campaign, identity is used to manage eligibility and participation but is not attached to answers in the team’s ordinary results. Free text can still identify its author indirectly.

![Satisfaction questionnaire with rating, practice feedback and an optional suggestion](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/22-satisfaction-questionnaire.png)

After closure, Alex sees three demo responses. The average is 8.7/10, but views on practice time differ. The report shows the distribution and comments rather than hiding that contrast behind an average.

![Campaign summary with three responses, rating distribution and practice comments](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/3b8630d0e61c17ce5f338bfcd8f1800e86568e61/captures/en/23-feedback-results.png)

The team adds more keyboard practice and a form label example, then publishes V2. The first cohort remains attached to V1. The next session can use V2 without rewriting the previous cohort’s history.

~~~mermaid
flowchart TD
    A["Draft learning path"] --> B["Published V1"]
    B --> C["Cohort 1: copy of V1"]
    A --> D["Improved draft"]
    D --> E["Published V2"]
    E --> F["Cohort 2: copy of V2"]
~~~

A copy per session costs storage and requires a boundary between reference content and live delivery records. It makes later catalogue improvements safe for the historical record.

[Explore path and session versioning](Learning-paths-and-sessions) · [English wiki home](English).
