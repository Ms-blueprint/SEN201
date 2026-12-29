# SEN 201 LAB 2: SOFTWARE PROCESSES, ASSESSMENT AND PROCESS METRICS

*Name: IDOWU DEBORAH OLUWAGBEMISOLA*  
*Matric Number:* 2025/1/107907SW

## 1. Objectives

The objectives of this laboratory exercise are:

1.  To match appropriate software process models to different project requirements.

2.  To assess software process maturity and develop an improvement roadmap.

3.  To calculate and interpret software process metrics.

## 2. Tools and Environment

The following tools and resources were used to complete the laboratory exercise:

- Laptop

- Microsoft Word

- Git

- GitHub

*GitHub Repository:* https://github.com/ms-blueprint/SEN201  
*Repository Folder:* Lab02/  
*Release Tag:* lab-02

## 3. Exercise 1: Process Model Selection Matrix

Different software projects require different development models depending on their requirements, risks and delivery needs.

| *Project Profile*           | *Recommended Model* | *Requirement Stability* | *Risk and cadence*                     | *Justification*                                                                                                        |
|-------------------------------|-----------------------|---------------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Medical infusion control      | Spiral                | Fairly stable             | Very high risk; validation at each cycle | Spiral is suitable because it analyses and reduces risks throughout development, helping to address safety requirements. |
| University portal             | Agile (Scrum)         | Changing                  | Moderate risk; 2–4 week cycles           | Agile supports changing requirements through iterative development and regular user feedback.                            |
| AI-assisted grading prototype | Prototyping           | Unclear                   | High uncertainty; early demonstrations   | Prototyping allows stakeholders to examine early versions and clarify their requirements.                                |
| Government tax module         | Waterfall             | Fixed                     | Low to moderate risk; planned release    | Waterfall supports sequential development, planned delivery and detailed documentation.                                  |

## 4. Exercise 2: Process Maturity Assessment and Roadmap

### Initial Process Maturity Assessment

The organisation is rated at *Level 1 (Initial)* because its development process depends heavily on individual effort. Coding standards are not documented, root causes of problems are rarely analysed, and software builds are frequently delivered late. These conditions indicate that the development process is not properly established or consistently managed.

### Three-Step Roadmap to Level 2 (Repeatable)

*Step 1: Plan and Track*

The team should document project requirements, estimate tasks, assign responsibilities and monitor progress weekly. This will help ensure that development activities are properly planned and tracked.

*Step 2: Control Changes*

The team should use Git for version control to track code changes, manage updates and maintain stable project versions. Release tags should also be used to identify approved versions and support repeatable builds.

*Step 3: Assure Quality*

The organization should establish documented coding standards, conduct code reviews before merging changes and maintain a defect log. These practices will help improve consistency and identify problems earlier.

### Figure 1: Process Maturity Progression

The diagram illustrates the progression from Level 1 (Initial) to Level 2 (Repeatable) through planning and tracking, change control and quality assurance.

![Process maturity progression from Level 1 to Level 2]Lab02/figure 1.jpeg

Figure 1: Vertical progression from Level 1 (Initial) through the three improvement steps to Level 2 (Repeatable).

## 5. Exercise 3: Process Metrics

### A. Defect Removal Efficiency (DRE)

The project recorded 40 total defects. Of these, 28 were identified internally before release, while 12 were discovered by users.

*Formula:*

DRE = (Defects found before release / Total defects) × 100

*Calculation:*

DRE = (28 / 40) × 100

*Result: DRE = 70%*

*Interpretation:*

A DRE of 70% means that 30% of the defects escaped to users. This indicates that testing and code reviews need improvement to identify more defects before release.

### B. Rework Ratio

The initial coding effort was 160 person-hours, while fixing defects required an additional 48 person-hours.

*Total Effort:*

Total Effort = Initial Coding Effort + Rework Effort

Total Effort = 160 + 48 = *208 person-hours*

*Formula:*

Rework Ratio = (Rework Effort / Total Effort) × 100

*Calculation:*

Rework Ratio = (48 / 208) × 100

*Result: Rework Ratio = 23.1%*

*Interpretation:* A rework ratio of 23.1% means that approximately 23.1% of the total project effort was spent correcting problems rather than developing new features. This suggests that defects need to be prevented and identified earlier.

## 7. Reflection on Engineering Trade-offs

Balancing Agile's speed with Spiral's rigorous risk analysis requires upfront investment in planning and code reviews.

This discipline ultimately improves our 70% DRE and lowers the 23.1% Rework Ratio, shifting the team from unpredictable heroic effort to a controlled process.
