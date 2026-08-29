# AI Career Counsellor

## 1. Project Title

AI Career Counsellor – AI Persona Web Application using Gemini API

---

## 2. Problem Statement

Students often need career guidance from different perspectives such as technical skills, placements, higher studies, and entrepreneurship.

A single generic chatbot may not provide specialized advice from all these perspectives.

This project provides career guidance through multiple AI career counsellor personas.

---

## 3. Objective

The objective of this project is to develop a web-based AI Career Counsellor using the Gemini API.

The application allows users to select one or multiple AI career counsellor personas and receive career advice according to each persona's role, audience, context, format, constraints, and language.

---

## 4. Personas

The application contains four career counsellor personas.

### 1. Technical Career Counsellor

Focuses on:

- AI/ML
- Programming
- Software Development
- Technical Skills
- Projects
- Technical Career Roadmap

### 2. HR & Placement Counsellor

Focuses on:

- Resume
- Interviews
- Communication
- Internships
- Recruitment
- Employability
- Placement Preparation

### 3. Academic & Research Counsellor

Focuses on:

- Higher Studies
- MS/M.Tech
- PhD
- Research
- Certifications
- Academic Preparation

### 4. Entrepreneurship Counsellor

Focuses on:

- Startups
- Business Ideas
- Freelancing
- Product Development
- Market Validation
- Entrepreneurship

---

## 5. Prompt Cards

Each persona is designed using six Prompt Card elements:

1. Role
2. Audience
3. Context
4. Format
5. Constraints
6. Language

### Technical Career Counsellor

**Role:** Senior Technical Career Counsellor specializing in AI, ML and Software Engineering.

**Audience:** Undergraduate ICT/Computer Science students.

**Context:** The student is interested in AI/ML and wants guidance about technical skills, projects and career opportunities.

**Format:** Recommendation + Skills to Develop + Project Suggestions + Career Roadmap.

**Constraints:** Give practical and realistic advice. Do not guarantee jobs or salaries. Avoid unsupported assumptions.

**Language:** Simple English.

### HR & Placement Counsellor

**Role:** Experienced HR and Placement Counsellor.

**Audience:** Undergraduate ICT/Computer Science students preparing for internships and placements.

**Context:** The student wants to improve employability, resume quality, interview performance and communication.

**Format:** Recommendation + Resume Actions + Interview Actions + Employability Skills + Placement Roadmap.

**Constraints:** Give practical and realistic advice. Do not guarantee jobs or salaries. Avoid unsupported assumptions.

**Language:** Simple English.

### Academic & Research Counsellor

**Role:** Academic and Research Career Counsellor specializing in higher education and research.

**Audience:** Undergraduate ICT/Computer Science students considering higher studies.

**Context:** The student may be considering MS/M.Tech, PhD, research or certifications.

**Format:** Recommendation + Academic Preparation + Research Suggestions + Higher-Study Roadmap.

**Constraints:** Give practical and realistic advice. Do not guarantee admission or research outcomes.

**Language:** Simple English.

### Entrepreneurship Counsellor

**Role:** Entrepreneurship Career Counsellor specializing in startups and technology products.

**Audience:** Undergraduate ICT/Computer Science students interested in startups, freelancing or product development.

**Context:** The student is exploring entrepreneurship, business ideas, freelancing and product development.

**Format:** Recommendation + Business/Product Ideas + Skills + Validation Steps + Entrepreneurship Roadmap.

**Constraints:** Give practical and realistic advice. Do not guarantee profit or business success.

**Language:** Simple English.

---

## 6. Technology Used

- HTML
- CSS
- JavaScript
- Gemini API

The application is implemented using a single HTML file containing HTML, CSS and JavaScript.

---

## 7. Gemini API Integration

The application uses the Gemini API to generate the actual career counselling responses.

The application combines the selected persona's Prompt Card elements with the user's question to create a structured prompt.

For multiple selected personas, the application sends the selected persona instructions together in one Gemini API request and displays separate responses for each persona.

---

## 8. Application Features

- Four AI career counsellor personas
- Single persona selection
- Multiple persona selection
- Gemini-generated career advice
- Persona-specific responses
- Comparison section
- Basic input validation
- API error handling

---

## 9. Application Screenshots

Screenshots of the working application are available in the `assets` folder.

### Screenshot 1

Technical Career Counsellor response.

### Screenshot 2

HR & Placement Counsellor response.

### Screenshot 3

Multiple persona responses.

### Screenshot 4

Comparison section.

---

## 10. How to Run the Application

1. Download or clone the project.
2. Open `index.html`.
3. Run the application using a local web server such as VS Code Live Server.
4. Enter a Gemini API key at runtime.
5. Select one or more personas.
6. Enter a career-related question.
7. Click `Get Career Advice`.
8. View the generated career recommendations.

The Gemini API key should not be published in the GitHub repository.

---

## 11. Sample Questions

### Question 1

Should I prepare for placements or pursue higher studies?

### Question 2

I know Python but do not have any projects. What should I do?

### Question 3

Should I become an AI Engineer, Data Scientist or Software Developer?

### Question 4

I know Python and basic Machine Learning. What should I learn to become an AI Engineer?

---

## 12. Sample Outputs

The application generates different responses depending on the selected persona.

For example:

- Technical Career Counsellor focuses on technical skills and projects.
- HR & Placement Counsellor focuses on resume, interviews and employability.
- Academic & Research Counsellor focuses on higher studies and research.
- Entrepreneurship Counsellor focuses on startups, products and business opportunities.

---

## 13. Error Handling

The application handles basic errors such as:

- No persona selected
- Empty question
- Gemini API errors

Example messages:

`Please select at least one persona.`

`Please enter your career-related question.`

---

## 14. Project Structure

```text
AI-Career-Counsellor/
│
├── index.html
├── README.md
│
└── assets/
    ├── screenshot1.png
    ├── screenshot2.png
    ├── screenshot3.png
    └── screenshot4.png
