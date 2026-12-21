# EX.NO.10 – CONTENT CREATION USING PROMPT PATTERNS

**Experiment:** Content Creation (Reports, Articles, Case Studies, etc.) Using Prompt Patterns

**Date:** 05-12-2026

**Register Number:** 212224220027

**Name:** ENBANATHAN V

---

# 1. AIM

To demonstrate how various prompting techniques such as Query Decomposition, Decision Making, Answer Engineering, Fact Checklist, Tail Generation, Menu Actions, and Semantic Filtering can be employed to create content such as reports, articles, case studies, and creative works using ChatGPT or similar AI models.

The objective is to understand how different prompt structures improve the quality, coherence, accuracy, creativity, and organization of AI-generated content.

---

# 2. INTRODUCTION

Prompt Engineering is the process of designing and refining instructions given to Artificial Intelligence models to generate relevant and meaningful outputs.

ChatGPT and other Large Language Models (LLMs) can generate different types of content, including educational articles, technical reports, business case studies, research papers, and creative stories.

However, the quality of generated content depends on how the prompts are designed.

This experiment demonstrates how different Prompt Engineering patterns can improve AI-generated content through structured instructions, decision-making, content filtering, fact verification, and iterative refinement.

# 3. OBJECTIVES

1. Understand different Prompt Engineering patterns.
2. Generate content using basic prompts.
3. Improve content using advanced prompting techniques.
4. Compare different versions of AI-generated content.
5. Evaluate generated content for accuracy and coherence.
6. Develop polished content using iterative prompting.
7. Understand the practical applications of Prompt Engineering.

---

# 4. PROMPT ENGINEERING PATTERNS

The following seven Prompt Engineering patterns are used in this experiment.

| No. | Prompt Pattern | Description |
|---|---|---|
| 1 | Query Decomposition | Breaks complex queries into smaller, manageable tasks. |
| 2 | Decision Making | Asks AI to select the most suitable option from multiple choices. |
| 3 | Answer Engineering | Specifies the structure, format, and details required in the answer. |
| 4 | Fact Checklist | Checks generated information against reliable sources and available facts. |
| 5 | Tail Generation | Extends existing content logically with additional information. |
| 6 | Menu Actions | Provides multiple actions and guides AI to select or perform the appropriate action. |
| 7 | Semantic Filter | Filters generated content based on relevance, tone, style, and accuracy. |

## 4.1 Query Decomposition

Divides a complex question into smaller tasks to generate more organized answers.

## 4.2 Decision Making

Allows the AI model to compare multiple choices and select the most appropriate option based on specified conditions.

## 4.3 Answer Engineering

Provides detailed instructions about the output structure, format, language, and content.

## 4.4 Fact Checklist

Ensures that the generated information is supported by reliable sources and avoids unsupported claims.

## 4.5 Tail Generation

Extends previously generated content by adding relevant details and continuing the discussion logically.

## 4.6 Menu Actions

Presents different actions or choices and instructs the AI to select and execute the required action.

## 4.7 Semantic Filter

Filters irrelevant information and controls the tone, style, and relevance of the generated content.

---

# 5. SELECTED TEST CASE SCENARIOS

Two content generation scenarios are selected from the given list.

| Test Case | Content Generation Scenario | Content Type |
|---|---|---|
| 1 | How to Build an E-commerce Website | Educational Article |
| 2 | Artificial Intelligence Impact on Healthcare | Educational Article |

**Reason for Selection:**

These topics are related to modern technology and real-world applications. They help demonstrate how Prompt Engineering can be used to generate technical and educational content.

---

# TEST CASE 1: HOW TO BUILD AN E-COMMERCE WEBSITE

## 6. CONTENT SELECTION

**Topic:** How to Build an E-commerce Website

**Content Type:** Educational Article

**Objective:** To generate an educational article explaining the development process of an e-commerce website using different Prompt Engineering patterns.

## 6.1 FIRST DRAFT – BASIC PROMPT

**Prompt:**

```text
Write an article about how to build an e-commerce website.
```

**Generated First Draft:**

An e-commerce website is an online platform that allows customers to purchase products through the internet.

To build an e-commerce website, frontend technologies such as HTML, CSS, and JavaScript are used to create the user interface.

A backend is required to manage users, products, and orders. A database stores customer and product information. Payment gateways allow customers to make online transactions.

After development, the website should be tested and deployed.

**Observation:**

The basic prompt generates a simple article but does not provide detailed development steps or technical explanations.

## 6.2 REFINED PROMPT – QUERY DECOMPOSITION

**Prompt:**

```text
Explain how to build an e-commerce website by dividing
the process into smaller steps.

Include:

1. Requirement Analysis
2. Frontend Development
3. Backend Development
4. Database Design
5. Payment Integration
6. Testing
7. Deployment

Explain each step using simple technical language.
```

**Generated Output:**

### Steps to Build an E-commerce Website

**1. Requirement Analysis**

Identify the purpose of the website, target customers, and required features such as user registration, product search, shopping cart, and online payment.

**2. Frontend Development**

Use HTML, CSS, JavaScript, or React.js to create an attractive and responsive user interface.

**3. Backend Development**

Use technologies such as Node.js, Python, or Java to manage user accounts, products, and orders.

**4. Database Design**

Use MySQL or MongoDB to store customer details, product information, and order records.

**5. Payment Integration**

Integrate a secure payment gateway to support online transactions.

**6. Testing**

Test the website's functionality, security, responsiveness, and performance.

**7. Deployment**

Host the website on a suitable cloud platform and make it available to users.

**Observation:** Query Decomposition improves the organization and completeness of the article.

## 6.3 MULTIPLE VERSIONS – DECISION MAKING

**Prompt:**

```text
Act as a web development expert.

Choose a suitable technology stack for a beginner-friendly
e-commerce website.

Consider:

1. React.js
2. Node.js
3. MySQL
4. Python
5. HTML, CSS, JavaScript

Select appropriate technologies and explain why
they are suitable for this project.
```

**Generated Output:**

### Selected Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | React.js | User interface development |
| Styling | CSS | Website design |
| Backend | Node.js | Server-side operations |
| Database | MySQL | Data storage |
| Payment | Payment Gateway API | Online transactions |

**Reason for Selection:**

React.js supports reusable interface components. Node.js handles backend operations, while MySQL provides structured data storage.

**Observation:** Decision Making helps select suitable technologies based on the project requirements.

## 6.4 MULTIPLE VERSIONS – ANSWER ENGINEERING

**Prompt:**

```text
Act as a professional technical content writer.

Explain how to build an e-commerce website.

Organize the answer into:

1. Introduction
2. Technologies Required
3. Development Process
4. Main Features
5. Security Requirements
6. Conclusion

Use headings, bullet points, and simple technical English.
```

**Generated Output:**

### Main Features of an E-commerce Website

- User registration and login.
- Product listing and search.
- Shopping cart.
- Online payment.
- Order tracking.
- Admin dashboard.

### Security Requirements

- HTTPS communication.
- Secure user authentication.
- Input validation.
- Secure payment integration.
- Protection of customer information.

**Observation:** Answer Engineering improves the formatting and structure of the generated article.

## 6.5 MULTIPLE VERSIONS – FACT CHECKLIST

**Prompt:**

```text
Review the e-commerce website development article.

Check:

1. Whether the technologies are suitable.
2. Whether the development steps are logical.
3. Whether the security information is correct.
4. Whether unsupported claims are included.

Identify information that needs verification.
Use technically accurate information.
```

**Generated Output:**

An e-commerce website requires frontend, backend, and database technologies to work together.

The frontend allows users to interact with the website, while the backend processes requests and manages business logic.

The database stores important information such as products, customers, and orders.

Security features such as HTTPS, secure authentication, and proper payment integration are important for protecting customer information.

**Observation:** Fact Checklist encourages verification of technical information and reduces unsupported claims.

## 6.6 MULTIPLE VERSIONS – TAIL GENERATION

**Prompt:**

```text
Continue the e-commerce website article by adding
more details about future improvements.

Include:

1. Artificial Intelligence integration.
2. Personalized product recommendations.
3. Chatbot support.
4. Mobile commerce.
5. Cloud hosting.

Maintain the same educational tone and connect
the new content logically with the existing article.
```

**Generated Output:**

Modern e-commerce websites can be improved by integrating Artificial Intelligence.

AI-based recommendation systems can suggest products based on customer interests and browsing activities.

Chatbot systems can assist customers with basic queries, while mobile-friendly designs improve accessibility.

Cloud hosting provides scalable infrastructure to support website operations as the number of users increases.

**Observation:** Tail Generation extends the article with additional relevant information.

## 6.7 MULTIPLE VERSIONS – MENU ACTIONS

**Prompt:**

```text
Act as an e-commerce content development assistant.

Choose the most suitable action:

1. Explain the development process.
2. Suggest suitable technologies.
3. Identify security requirements.
4. Add future improvements.
5. Generate a final article.

Select the action that produces the most useful
educational content.

Generate the selected content.
```

**Generated Output:**

The most suitable action is Option 5: Generate a Final Article.

The article should combine the development process, technologies, security requirements, and future improvements into a single structured educational document.

**Observation:** Menu Actions provides a structured method for selecting the required content generation task.

## 6.8 MULTIPLE VERSIONS – SEMANTIC FILTER

**Prompt:**

```text
Filter the e-commerce website article.

Requirements:

1. Remove irrelevant information.
2. Keep only important technical details.
3. Use simple educational English.
4. Maintain a formal tone.
5. Avoid exaggerated claims.
6. Organize the content with suitable headings.
```

**Generated Output:**

The filtered article focuses on the essential development process, technologies, website features, security requirements, and future improvements.

Unnecessary details and unrelated information are removed.

**Observation:** Semantic Filtering improves relevance, readability, and consistency.

## 6.9 FINAL VERSION – POLISHED ARTICLE

# How to Build an E-commerce Website

An e-commerce website is an online platform that allows customers to browse products, add items to their shopping carts, and purchase products through the internet.

Developing an e-commerce website involves several important stages.

### 1. Requirement Analysis

The first step is to identify the purpose of the website, target customers, and required functionalities. Features such as user registration, product search, shopping cart, and online payment are planned during this stage.

### 2. Frontend Development

Frontend development focuses on creating the user interface. HTML, CSS, JavaScript, and React.js can be used to build an attractive and responsive website.

### 3. Backend Development

The backend manages the main operations of the website. Technologies such as Node.js and Express.js can be used to handle user accounts, product information, and order processing.

### 4. Database Management

A database such as MySQL is used to store customer details, product information, and transaction records. Proper database design helps maintain organized information.

### 5. Payment Integration

Payment gateway integration allows customers to complete online purchases. Secure payment processing is important to protect transaction information.

### 6. Testing and Deployment

The website should be tested for functionality, security, responsiveness, and performance. After successful testing, it can be deployed using a suitable hosting platform.

### 7. Future Improvements

Artificial Intelligence can be integrated to provide personalized product recommendations and chatbot assistance. Cloud hosting and mobile-friendly interfaces can further improve the user experience.

### Conclusion

Building an e-commerce website involves planning, frontend development, backend development, database management, payment integration, testing, and deployment. Proper use of web technologies helps create a secure and user-friendly online shopping platform.

---

# TEST CASE 2: ARTIFICIAL INTELLIGENCE IMPACT ON HEALTHCARE

## 7. CONTENT SELECTION

**Topic:** Artificial Intelligence Impact on Healthcare

**Content Type:** Educational Article

**Objective:** To generate an educational article explaining the applications, benefits, challenges, and future opportunities of Artificial Intelligence in healthcare using different Prompt Engineering patterns.

## 7.1 FIRST DRAFT – BASIC PROMPT

**Prompt:**

```text
Write an article about the impact of Artificial
Intelligence in healthcare.
```

**Generated First Draft:**

Artificial Intelligence is changing the healthcare industry. It helps doctors analyze medical images, identify possible diseases, manage patient records, and improve hospital services.

AI-powered systems can process large amounts of medical information and support healthcare professionals in making decisions.

However, data privacy and accuracy are important challenges.

**Observation:**

The basic prompt generates a general introduction but does not provide detailed applications, benefits, and challenges.

## 7.2 REFINED PROMPT – QUERY DECOMPOSITION

**Prompt:**

```text
Explain the impact of Artificial Intelligence in
healthcare by dividing the topic into smaller sections.

Include:

1. Applications
2. Benefits
3. Challenges
4. Future Opportunities

Explain each section using simple language.
```

**Generated Output:**

### 1. Applications of AI in Healthcare

- Medical image analysis.
- Disease detection support.
- Patient data management.
- Virtual health assistants.
- Drug discovery research.

### 2. Benefits

- Faster analysis of medical information.
- Improved workflow efficiency.
- Assistance in identifying possible diseases.
- Better management of patient records.

### 3. Challenges

- Patient data privacy.
- High implementation costs.
- Possibility of incorrect predictions.
- Need for human supervision.

### 4. Future Opportunities

- Personalized healthcare support.
- Advanced medical research.
- Improved hospital management.
- Early identification of potential health risks.

**Observation:** Query Decomposition produces a more detailed and organized explanation.

## 7.3 MULTIPLE VERSIONS – DECISION MAKING

**Prompt:**

```text
Act as a healthcare technology researcher.

Select the three most important applications of
Artificial Intelligence in healthcare.

Consider:

1. Medical Image Analysis
2. Virtual Health Assistants
3. Drug Discovery
4. Patient Data Management
5. Hospital Administration

Select three applications and explain why
they are useful with practical examples.
```

**Generated Output:**

### Three Important Applications of AI in Healthcare

**1. Medical Image Analysis**

AI systems can analyze X-rays, CT scans, and MRI images to identify patterns that may indicate diseases. These systems can assist radiologists in reviewing medical images.

**2. Virtual Health Assistants**

AI-powered assistants can provide general health information, answer basic questions, and help patients navigate healthcare services.

**3. Drug Discovery**

AI can help researchers analyze biological and chemical data to identify potential drug candidates and support medical research.

**Observation:** Decision Making helps identify relevant applications based on the given requirements.

## 7.4 MULTIPLE VERSIONS – ANSWER ENGINEERING

**Prompt:**

```text
Act as a professional healthcare technology writer.

Generate an educational article about Artificial
Intelligence in healthcare.

Use the following structure:

1. Introduction
2. Applications
3. Advantages
4. Challenges
5. Future Scope
6. Conclusion

Use clear headings, bullet points, and simple
technical English.
```

**Generated Output:**

### Advantages of AI in Healthcare

- Helps analyze medical information.
- Supports healthcare professionals.
- Improves administrative efficiency.
- Assists medical research.
- Supports medical image analysis.

### Challenges of AI in Healthcare

- Data privacy concerns.
- Incorrect AI predictions.
- High implementation costs.
- Potential bias in AI systems.
- Need for human supervision.

**Observation:** Answer Engineering creates a properly structured educational article.

## 7.5 MULTIPLE VERSIONS – FACT CHECKLIST

**Prompt:**

```text
Review the AI healthcare article.

Verify:

1. Whether the applications are realistic.
2. Whether the benefits are properly explained.
3. Whether the challenges are included.
4. Whether AI is incorrectly presented as
   a replacement for doctors.

Avoid unsupported medical claims.
Use reliable and accurate information.
```

**Generated Output:**

Artificial Intelligence can support healthcare professionals through medical image analysis, patient data management, and medical research.

However, AI systems may produce incorrect predictions or biased results. Their performance depends on the quality of the data and the methods used.

AI-generated results should be reviewed by qualified healthcare professionals before making medical decisions.

**Observation:** Fact Checklist encourages responsible and accurate medical information generation.

## 7.6 MULTIPLE VERSIONS – TAIL GENERATION

**Prompt:**

```text
Extend the healthcare article by discussing
future developments in Artificial Intelligence.

Include:

1. Personalized Healthcare.
2. AI-Assisted Medical Research.
3. Predictive Healthcare.
4. Smart Hospital Management.

Continue the discussion logically using
a formal educational tone.
```

**Generated Output:**

In the future, Artificial Intelligence may support personalized healthcare by helping professionals analyze patient information and identify individual health patterns.

AI-assisted medical research may help researchers analyze large datasets and investigate potential treatments.

Predictive healthcare systems may help identify possible health risks, while smart hospital management systems may improve resource allocation and administrative activities.

**Observation:** Tail Generation extends the discussion with future developments.

## 7.7 MULTIPLE VERSIONS – MENU ACTIONS

**Prompt:**

```text
Act as a healthcare content development assistant.

Choose the most appropriate action:

1. Explain AI applications.
2. List healthcare benefits.
3. Analyze AI challenges.
4. Discuss future opportunities.
5. Generate a complete educational article.

Select Option 5 and combine relevant information.

Use formal but simple English.
Avoid unsupported medical claims.
Do not suggest that AI replaces doctors.
```

**Generated Output:**

The most appropriate action is Option 5: Generate a Complete Educational Article.

The article should explain the applications, benefits, challenges, and future opportunities of AI in healthcare while emphasizing the importance of professional medical supervision.

**Observation:** Menu Actions helps select and organize the required content.

## 7.8 MULTIPLE VERSIONS – SEMANTIC FILTER

**Prompt:**

```text
Filter the AI healthcare article.

Requirements:

1. Remove irrelevant information.
2. Retain important healthcare applications.
3. Use formal educational English.
4. Avoid unsupported medical claims.
5. Maintain a clear and logical structure.
6. Include relevant challenges and limitations.
```

**Generated Output:**

The filtered article focuses on the major healthcare applications of AI, its benefits, challenges, and future opportunities.

Unnecessary details and unsupported statements are removed.

**Observation:** Semantic Filtering improves relevance, clarity, and consistency.

## 7.9 FINAL VERSION – POLISHED ARTICLE

# Artificial Intelligence Impact on Healthcare

Artificial Intelligence (AI) is becoming an important technology in the healthcare industry. It helps healthcare professionals analyze medical information, improve hospital operations, and support medical research.

### 1. Medical Image Analysis

One of the major applications of AI is medical image analysis. AI systems can examine X-rays, CT scans, and MRI images to identify patterns that may help doctors detect diseases.

### 2. Patient Data Management

AI can help hospitals organize large amounts of patient information and improve administrative activities. It can assist healthcare professionals in accessing and analyzing relevant patient records.

### 3. Drug Discovery

AI is also used in drug discovery research. It helps researchers analyze large datasets and identify potential drug candidates, supporting the development of new medicines.

### 4. Virtual Health Assistants

AI-powered virtual assistants can provide general health information, answer basic questions, and help patients navigate healthcare services.

### 5. Challenges

Although AI provides many benefits, it also has challenges. Data privacy, security, high implementation costs, and incorrect predictions are some of the major concerns.

AI systems may produce biased or inaccurate results if they are trained using incomplete or unsuitable data. Therefore, AI-generated results should always be reviewed by qualified healthcare professionals.

### 6. Future Scope

In the future, AI may contribute to personalized healthcare, improved medical research, predictive healthcare, and more efficient hospital management.

### Conclusion

Artificial Intelligence has the potential to improve the healthcare industry by supporting medical image analysis, research, and hospital management. However, it should be used responsibly with proper human supervision, data protection, and ethical practices.

---

# 8. COMPARISON OF MULTIPLE PROMPT VERSIONS

The following table demonstrates how different prompt structures affect the quality of AI-generated content.

| Version | Prompt Pattern | Output Improvement |
|---|---|---|
| V1 | Basic Prompt | Generates simple initial content |
| V2 | Query Decomposition | Improves content organization |
| V3 | Decision Making | Selects relevant information |
| V4 | Answer Engineering | Improves structure and formatting |
| V5 | Fact Checklist | Encourages factual verification |
| V6 | Tail Generation | Adds additional relevant details |
| V7 | Menu Actions | Selects appropriate content generation actions |
| V8 | Semantic Filter | Removes irrelevant information |
| V9 | Final Combined Prompt | Produces polished content |

## Overall Comparison

| Evaluation Criteria | Basic Prompt | Refined Prompt |
|---|---|---|
| Content Depth | Limited | Detailed |
| Organization | Basic paragraphs | Structured headings |
| Relevance | General | Topic-focused |
| Accuracy | Requires verification | Includes fact-checking instructions |
| Tone | General | Controlled |
| Completeness | Limited information | More comprehensive |
| Readability | Simple | Clear and organized |

---

# 9. AI OUTPUT EVALUATION

Both generated articles are evaluated using the following criteria.

| Criteria | E-commerce Article | Healthcare Article |
|---|---|---|
| Coherence | Logical development steps | Logical explanation of applications |
| Creativity / Originality | Includes modern e-commerce features | Covers different healthcare applications |
| Accuracy | Technically relevant information | Medically cautious information |
| Tone and Style | Educational | Formal and educational |
| Completeness | Covers the development process | Covers applications, benefits, and challenges |
| Structure | Organized headings and steps | Organized sections and explanations |

## Evaluation Method

1. Generate content using a basic prompt.
2. Generate content using refined prompts.
3. Compare the generated versions.
4. Verify factual claims against reliable sources.
5. Check the relevance and completeness of the content.
6. Identify unnecessary or unsupported information.
7. Select the most suitable final version.

## Evaluation Result

The refined prompts generated more detailed and organized content compared to the basic prompts.

Query Decomposition improved organization, Decision Making helped select relevant information, and Answer Engineering improved formatting.

Fact Checklist encouraged verification, while Tail Generation added useful details. Menu Actions and Semantic Filtering helped select and refine the content.

The final versions were more complete, readable, and relevant to their respective topics.

*Note: This is a qualitative evaluation. No numerical accuracy scores or experimental measurements are claimed.*

---

# 10. ETHICAL CONSIDERATIONS

1. **Accuracy:** AI-generated information should be checked using reliable sources.
2. **Privacy:** Confidential documents and personal information should not be uploaded without authorization.
3. **Plagiarism:** AI-generated content should not be presented as original research without appropriate review and disclosure.
4. **Bias:** Generated content should be checked for biased or misleading information.
5. **Copyright:** Copyright rules should be respected when using external research materials.
6. **Human Supervision:** AI-generated content should be reviewed by humans before important decisions or academic submission.
7. **Transparency:** AI assistance should be disclosed when required by academic guidelines.

---

# 11. PRACTICAL DEMONSTRATION

The practical demonstration is performed using ChatGPT.

## Demonstration 1: E-commerce Website

**Step 1:** Open ChatGPT.

**Step 2:** Enter the basic prompt:

```text
Write an article about how to build an e-commerce website.
```

**Step 3:** Observe and record the first generated draft.

**Step 4:** Apply Query Decomposition to divide the development process into smaller steps.

**Step 5:** Apply Decision Making to select suitable technologies.

**Step 6:** Apply Answer Engineering to structure the article.

**Step 7:** Apply Fact Checklist to verify the technical information.

**Step 8:** Apply Tail Generation to extend the content.

**Step 9:** Apply Menu Actions and Semantic Filtering to refine the article.

**Step 10:** Generate and review the final polished article.

## Demonstration 2: AI in Healthcare

**Step 1:** Open ChatGPT.

**Step 2:** Enter the basic prompt:

```text
Write an article about the impact of Artificial Intelligence
in healthcare.
```

**Step 3:** Observe and record the first generated draft.

**Step 4:** Apply Query Decomposition to identify applications, benefits, challenges, and future scope.

**Step 5:** Apply Decision Making to select important applications.

**Step 6:** Apply Answer Engineering to organize the article.

**Step 7:** Apply Fact Checklist to review factual information.

**Step 8:** Apply Tail Generation to extend the discussion.

**Step 9:** Apply Menu Actions and Semantic Filtering to refine the article.

**Step 10:** Generate and review the final polished article.

## Demonstration Evidence

The practical execution can be documented using screenshots of:

- Basic prompts and first drafts.
- Query Decomposition output.
- Decision Making output.
- Answer Engineering output.
- Fact Checklist output.
- Tail Generation output.
- Menu Actions output.
- Semantic Filtering output.
- Final polished articles.

**Platform Used:** ChatGPT.

---

# 12. PRESENTATION CONTENT

The following is the complete presentation outline for the experiment. It can be used directly to explain the practical work.

## Slide 1 – Title

**Content Creation Using Prompt Patterns**

Ex.No.10

Name: __________

Register Number: __________

## Slide 2 – Introduction

- Prompt Engineering is the process of designing effective AI instructions.
- Different prompts produce different outputs.
- Structured prompts improve content quality.
- ChatGPT is used for content generation.

## Slide 3 – Aim and Objectives

- Understand Prompt Engineering patterns.
- Generate content using basic prompts.
- Refine content using advanced prompts.
- Evaluate AI-generated outputs.

## Slide 4 – Prompt Engineering Patterns

Explain the seven patterns:

1. Query Decomposition.
2. Decision Making.
3. Answer Engineering.
4. Fact Checklist.
5. Tail Generation.
6. Menu Actions.
7. Semantic Filter.

## Slide 5 – Selected Test Cases

**Test Case 1:** How to Build an E-commerce Website.

**Test Case 2:** Artificial Intelligence Impact on Healthcare.

Both scenarios demonstrate educational content generation.

## Slide 6 – Test Case 1: E-commerce Website

- Basic prompt.
- Development steps.
- Technology selection.
- Security requirements.
- Final article.

## Slide 7 – Test Case 2: AI in Healthcare

- Basic prompt.
- Healthcare applications.
- Benefits and challenges.
- Future scope.
- Final article.

## Slide 8 – Prompt Iteration

Show the different versions:

- Basic prompt.
- Query Decomposition.
- Decision Making.
- Answer Engineering.
- Fact Checklist.
- Tail Generation.
- Menu Actions.
- Semantic Filtering.

## Slide 9 – AI Output Evaluation

Evaluate:

- Coherence.
- Creativity.
- Accuracy.
- Tone and Style.
- Completeness.
- Structure.

## Slide 10 – Practical Demonstration

Demonstrate the prompts using ChatGPT and compare the first drafts with the final polished articles.

## Slide 11 – Result and Conclusion

Explain how structured prompts improve the quality, coherence, relevance, and organization of AI-generated content.

---

# 13. REFERENCES

1. OpenAI – [ChatGPT](https://chatgpt.com/)
2. OpenAI – [Prompt Engineering Documentation](https://platform.openai.com/docs/guides/prompt-engineering)
3. Google Scholar – [Academic Research](https://scholar.google.com/)
4. arXiv – [Research Papers](https://arxiv.org/)
5. Semantic Scholar – [Research Literature](https://www.semanticscholar.org/)

---

# 14. DELIVERABLES

The experiment includes all four deliverables specified in the practical instructions.

## Deliverable 1: Complete Project Report

**Included in this README:**

- Aim and objectives.
- Introduction.
- Seven Prompt Engineering patterns.
- Two selected test case scenarios.
- First drafts.
- Refined content.
- Multiple prompt versions.
- Final polished articles.
- AI output evaluation.
- Ethical considerations.
- Result and conclusion.

**Status:** Included in this single README file.

## Deliverable 2: Prompt Repository

The complete reusable prompt repository is documented in Sections 6 and 7.

It contains prompts for:

- Basic content generation.
- Query Decomposition.
- Decision Making.
- Answer Engineering.
- Fact Checklist.
- Tail Generation.
- Menu Actions.
- Semantic Filtering.
- Final content generation.

All prompt texts are included directly in this README and can be copied and reused.

**Status:** Included in this single README file.

## Deliverable 3: Presentation

The complete 11-slide presentation content is included in Section 12.

It covers the introduction, objectives, prompt patterns, test cases, prompt iteration, output evaluation, demonstration, and conclusion.

**Status:** Complete presentation content included in this README.

## Deliverable 4: Demonstration

The practical demonstration instructions and execution sequence for both test cases are included in Section 11.

The demonstration uses ChatGPT to generate initial drafts, refine prompts, compare outputs, and produce final articles.

**Status:** Demonstration procedure included. Actual execution screenshots can be added below when captured.

### Demonstration Screenshot Placeholders

**Screenshot 1 – Basic Prompt Execution**

_Add actual ChatGPT screenshot here._

**Screenshot 2 – Refined Prompt Execution**

_Add actual ChatGPT screenshot here._

**Screenshot 3 – Multiple Prompt Versions**

_Add actual ChatGPT screenshot here._

**Screenshot 4 – Final Generated Content**

_Add actual ChatGPT screenshot here._

---

# 15. FINAL RESULT

The experiment was successfully designed using two content generation scenarios:

1. How to Build an E-commerce Website.
2. Artificial Intelligence Impact on Healthcare.

Different Prompt Engineering techniques, including Query Decomposition, Decision Making, Answer Engineering, Fact Checklist, Tail Generation, Menu Actions, and Semantic Filtering, were applied to generate and improve the content.

The experiment demonstrates that refined prompts produce more organized, detailed, relevant, and meaningful content compared to basic prompts.

---

# 16. CONCLUSION

By applying various Prompt Engineering techniques, high-quality content can be generated for different use cases, including educational articles, technical reports, business case studies, and creative works.

This experiment demonstrates how structured prompts can guide AI models like ChatGPT to create coherent, accurate, and engaging content.

The use of Query Decomposition, Decision Making, Answer Engineering, Fact Checklist, Tail Generation, Menu Actions, and Semantic Filtering improves the quality, structure, and relevance of generated content.

Thus, the experiment successfully demonstrates how Prompt Engineering can be used to generate, refine, evaluate, and improve content for different real-world applications.

---
