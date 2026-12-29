
![KIASE Project Banner](./assets/banner.svg)

<div align="center">

### Bilingual Malay–English Proverb Learning Website

**Final Year Project | Universiti Utara Malaysia | 2026**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Explore_KIASE-641C35?style=for-the-badge)](https://kiase-edu.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-641C35?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
![Streamlit](https://img.shields.io/badge/Streamlit-641C35?style=for-the-badge&logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-641C35?style=for-the-badge&logo=sqlite&logoColor=white)

<table>
<tr>
<td align="center" width="33%">
<h2>165</h2>
<strong>Malay Proverbs</strong>
</td>
<td align="center" width="33%">
<h2>64</h2>
<strong>English Idioms</strong>
</td>
<td align="center" width="33%">
<h2>229</h2>
<strong>Learning Entries</strong>
</td>
</tr>
<tr>
<td align="center">
<h2>66</h2>
<strong>Educational Illustrations</strong>
</td>
<td align="center">
<h2>2</h2>
<strong>Languages</strong>
</td>
<td align="center">
<h2>3</h2>
<strong>Target Year Levels</strong>
</td>
</tr>
</table>

</div>

---

## 01 — Project Overview

KIASE is a bilingual educational website developed to support the learning of Malay proverbs and English idioms among primary school pupils.

The project combines linguistics, translation, information technology and educational design to make figurative language more accessible through contextual explanations, bilingual equivalents, visual illustrations and interactive learning activities.

KIASE was developed as a Final Year Project for the Linguistics and Information Technology with Honours programme at Universiti Utara Malaysia.

### Original Research Title

**Pembangunan Laman Web Pembelajaran Peribahasa Dwibahasa BM–BI untuk Murid Tahun 4–6**

| Project Information | Details |
|---|---|
| Developer and Researcher | Nur Amani Syakirah |
| Institution | Universiti Utara Malaysia |
| Project Type | Final Year Project |
| Academic Year | 2026 |
| Domain | Educational Technology and Language Technology |
| Target Users | Primary school pupils, particularly Years 4–6 |
| Languages | Bahasa Melayu and English |
| Methodology | Rapid Application Development (RAD) |
| Evaluation Instrument | System Usability Scale (SUS) |

---

## 02 — Problem Statement

Figurative language presents learning challenges because its intended meaning cannot always be understood through literal interpretation.

Primary school pupils may encounter difficulties in:

- Understanding the contextual meaning of Malay proverbs.
- Identifying suitable English idiomatic equivalents.
- Distinguishing literal translation from meaning-based translation.
- Applying figurative expressions in appropriate situations.
- Accessing structured bilingual learning resources.

KIASE addresses these challenges through a centralised educational website that integrates linguistic information with interactive digital learning.

---

## 03 — Research Objectives

1. Develop a bilingual Malay–English proverb learning website for primary school pupils in Years 4–6.
2. Establish a bilingual proverb database based on KSSR Bahasa Melayu textbooks.
3. Evaluate the usability of KIASE using the System Usability Scale (SUS).

---

## 04 — Key Features

### Malay Proverb Learning

- Search Malay proverbs using keywords.
- Filter learning materials by year level and theme.
- Explore proverb meanings and contextual explanations.
- View English equivalents.
- Distinguish literal and meaning-based translations.
- Access example sentences and educational illustrations.

### English Idioms for Email Writing

English idioms are organised into practical themes to support contextual language learning:

- Feelings
- Health
- Hard Work
- Advice
- Sports
- Travel
- Celebrations

### Interactive Learning

- Malay-to-English multiple-choice quizzes.
- English-to-Malay multiple-choice quizzes.
- Quiz score summaries.
- Visual learning through illustrated expressions.
- Context-based language exploration.

### Administration

- Authenticated administrator access.
- Add, edit and delete learning records.
- Search and manage educational content.
- Import structured data.
- Export filtered records.

---
## System Interface Gallery

Explore the actual KIASE interface through its student learning environment, interactive assessments and administrative features.

### Student Learning Experience

| Homepage | Malay Proverb Exploration |
|:---:|:---:|
| ![Homepage](./assets/screenshots/01-homepage.png.png) | ![Malay Proverbs](./assets/screenshots/02-malay-proverbs.png.png) |
| Centralised learning interface and navigation. | Curriculum-based proverb exploration with search and filtering. |

| Bilingual Learning | English Idioms |
|:---:|:---:|
| ![Bilingual Learning](./assets/screenshots/03-bilingual-learning.png.png) | ![English Idioms](./assets/screenshots/04-english-idioms.png.png) |
| Bilingual equivalents, contextual meanings and illustrations. | Thematic English idioms for practical writing activities. |

<details>
<summary><strong>Interactive Learning & Assessment — View 3 screenshots</strong></summary>

<br>

### Interactive Quiz

![Interactive Quiz](./assets/screenshots/05-interactive-quiz.png.png)

Multiple-choice assessments supporting bilingual vocabulary reinforcement.

### Quiz Results

![Quiz Results](./assets/screenshots/06-quiz-results.png.png)

Immediate performance feedback upon completing an assessment.

### Sentence Construction Practice

![Sentence Practice](./assets/screenshots/12-sentence-practice.png.png)

Contextual language practice encouraging pupils to apply figurative expressions in sentences.

</details>

---

<details>
<summary><strong>Administration & Database Management — View 4 screenshots</strong></summary>

<br>

### Administrator Authentication

![Login Interface](./assets/screenshots/13-login-interface.png.png)

Authentication interface for administrator access.

### Administrative Dashboard

![Admin Dashboard](./assets/screenshots/08-admin-dashboard.png.png)

Centralised overview of educational content and database management functions.

### Learning Content Management

![Data Management](./assets/screenshots/09-data-management.png.png)

Structured management of bilingual learning records, including content creation, modification and deletion.

### Data Export

![Data Export](./assets/screenshots/10-data-export.png.png)

Export functionality supporting educational content management and data accessibility.

</details>

---

<details>
<summary><strong>Project Background & Developer Information — View screenshot</strong></summary>

<br>

![About KIASE](./assets/screenshots/07-about-project.png.png)

Project background, developer information and academic context behind the development of KIASE.

</details>

---

> All screenshots are taken from the KIASE website and demonstrate its implemented learning and administrative interfaces.

[Explore the Live Website](https://kiase-edu.streamlit.app/)

---

## 05 — Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Web Framework | Streamlit |
| Database | SQLite |
| Data Management | Excel and structured data files |
| Version Control | Git and GitHub |
| Deployment | Streamlit Community Cloud |
| Development Methodology | Rapid Application Development |
| Usability Evaluation | System Usability Scale |

---

## 06 — System Architecture

```mermaid
flowchart TD
    A[Users] --> B{User Role}
    B --> C[Student]
    B --> D[Administrator]

    C --> E[Learning Interface]
    E --> F[Malay Proverbs]
    E --> G[English Idioms]
    E --> H[Interactive Quizzes]

    D --> I[Authentication]
    I --> J[Content Management]
    J --> K[Add Edit Delete Records]
    J --> L[Data Import and Export]

    F --> M[Application Layer]
    G --> M
    H --> M
    K --> M
    L --> M

    M --> N[(SQLite Database)]
    M --> O[Educational Illustrations]
```

The diagram presents a conceptual overview of the system's main functional components.

---

## 07 — Linguistic Data Design

KIASE integrates linguistic information and educational content within a structured database.

| Data Component | Purpose |
|---|---|
| Malay Proverb | Original figurative expression |
| Meaning | Contextual interpretation |
| English Equivalent | Corresponding English expression |
| Literal Translation | Direct linguistic translation |
| Meaning-Based Translation | Translation based on intended meaning |
| Example Sentence | Contextual language application |
| Year Level | Curriculum-based classification |
| Theme | Contextual learning category |
| Illustration | Visual learning support |

### Linguistic Principles

- Semantic equivalence
- Contextual interpretation
- Figurative language
- Literal and meaning-based translation
- Cross-linguistic comparison
- Vocabulary acquisition

---

## 08 — Development Methodology

KIASE adopts the Rapid Application Development (RAD) methodology.

```mermaid
flowchart LR
    A[Requirements Planning] --> B[User Design]
    B --> C[Construction]
    C --> D[Cutover]
    C --> B
```

| Phase | Activities |
|---|---|
| Requirements Planning | Identify learning needs, curriculum scope and system requirements |
| User Design | Design interfaces, database structure and learning workflows |
| Construction | Implement features, integrate data and refine the website |
| Cutover | Deploy the website and conduct usability evaluation |

The iterative approach supports continuous refinement based on feedback and identified learning requirements.

---

## 09 — Usability Evaluation

KIASE incorporates feedback from primary school teachers to inform interface design and educational improvements.

### Areas of Feedback

- Readability and font size.
- Age-appropriate interface design.
- Educational illustrations.
- Colour selection.
- Clarity of example sentences.
- Ease of navigation.

### Design Improvements

Teacher feedback informed improvements such as:

- More visually engaging learning materials.
- Educational illustrations for figurative expressions.
- Improved readability.
- More accessible contextual explanations.
- Refinement of search and practice workflows.

The System Usability Scale (SUS) was selected as the formal usability evaluation instrument.

Detailed evaluation results will be documented separately using verified, anonymised research findings.

---

## 10 — My Contributions

As the developer and researcher of KIASE, my responsibilities include:

- Research planning and problem identification.
- Curriculum-based linguistic data collection.
- Bilingual content organisation.
- Translation and semantic analysis.
- Database design and management.
- User interface and user experience design.
- Python and Streamlit development.
- Implementation of learning and quiz modules.
- Educational illustration integration.
- Version control and cloud deployment.
- Teacher feedback collection.
- Usability evaluation planning and analysis.
- Academic documentation and project presentation.

---

## 11 — Interdisciplinary Knowledge

| Discipline | Application in KIASE |
|---|---|
| Linguistics | Analysis of figurative expressions and contextual meaning |
| Translation | Bilingual equivalence and meaning-based translation |
| Information Technology | Web development and database management |
| Human–Computer Interaction | User-centred educational interface design |
| Software Engineering | Iterative development and system documentation |
| Educational Technology | Interactive learning resources and assessments |
| Research Methodology | Requirements analysis and usability evaluation |

---

## 12 — Future Enhancements

Potential directions for further development include:

- Additional interactive learning exercises.
- Context-based sentence construction activities.
- Expanded bilingual learning content.
- Improved accessibility features.
- Learning progress tracking.
- Personalised learning recommendations.
- Further usability testing with primary school pupils.

---

## 13 — Live Demonstration

Explore the deployed KIASE website:

[![Explore KIASE](https://img.shields.io/badge/Explore_KIASE-Live_Website-641C35?style=for-the-badge)](https://kiase-edu.streamlit.app/)

---

## 14 — Repository Scope

This repository serves as a public technical and research showcase for KIASE.

The production source code, original research materials and full educational database are maintained separately in a private development repository.

Public documentation is intended to demonstrate the project's design, development methodology, technical implementation and interdisciplinary contributions without exposing confidential research materials or restricted data.

---

## 15 — Acknowledgements

This project was developed at Universiti Utara Malaysia with academic guidance from supervisors and feedback from participating primary school teachers.

---

<div align="center">

### KIASE

**Where language meets technology, and learning meets innovation.**

Developed by Nur Amani Syakirah

Universiti Utara Malaysia · 2026

[GitHub](https://github.com/cherryywyn) · [LinkedIn](https://www.linkedin.com/in/amanisykrh) · [Live Website](https://kiase-edu.streamlit.app/)

</div>
