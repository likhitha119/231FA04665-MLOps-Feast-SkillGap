Name: T.LIKHITHA
Register Number: 231FA04665
Section: 15

**PROBLEM STATEMENT:**

Curriculum–Industry Skill Gap
The curriculum-industry skill gap is the difference between skills taught in colleges and skills required by industries.

This project aims to:
1.Identify important industry skills – Find the technical and soft skills needed for jobs.
2.Analyze student skills – Study students' skills, CGPA, internships, and projects.
3.Predict placement – Predict whether a student is likely to get placed.
4.Improve curriculum – Help colleges update their courses according to industry needs and improve student employability.

This dataset is designed to analyze the alignment between student skills and industry expectations, ultimately predicting student placement outcomes. *   

**Number of Skills:** 
The dataset includes various technical and soft skills, along with experience-related factors. Specifically, there are: *   10 Technical Skills (`Programming_Skill`, `DSA_Skill`, `DBMS_Skill`, `OS_Skill`, `CN_Skill`, `Web_Development`, `Cloud_Computing`, `AI_ML`, `Cybersecurity`, `DevOps`) *   5 Soft Skills (`Communication`, `Teamwork`, `Problem_Solving`, `Critical_Thinking`, `Leadership`) *   4 Experience-related features (`Internship`, `Projects`, `Certifications`, `Hackathons`) * 

**Dataset Columns:** The original dataset contains 28 columns, covering participant demographics, skill assessments, experience, industry expectation, employability score, skill gap level, and placement status. *

**Target Variable:** The primary target variable is `Placement_Status`, which is a categorical variable indicating whether a student was 'Placed' or 'Not Placed'. For modeling, this was transformed into a binary `placement_target` (1 for Placed, 0 for Not Placed/Higher Studies). * 

**How Entries Were Created:**
The dataset was likely synthetically generated or compiled from various sources to simulate realistic student profiles and their outcomes. It's structured to reflect common factors considered in student placement scenarios, allowing for the analysis of skill gaps and predictive modeling.

**Feature Engineering
List every Feast feature and its meaning.**

Here are the Feast features and their meanings as defined in the feature_definitions.py file:
| Feature Name | Data Type | Description |
| :--- | :--- | :--- |
| `Age` | Int64 | Age of the participant |
| `Degree_Year` | Int64 | Year of degree completion |
| `CGPA` | Float32 | Cumulative Grade Point Average |
| `Gender` | String | Gender of the participant |
| `technical_skill_avg` | Float32 | Average technical skill score |
| `soft_skill_avg` | Float32 | Average soft skill score |
| `experience_index` | Float32 | Weighted index of experience factors |
| `skill_strength_avg` | Float32 | Average of technical and soft skill scores |
| `Industry_Expectation` | Float32 | Participant's industry expectation score |
| `industry_alignment_score` | Float32 | Score representing alignment with industry expectations |

**1.What is the entity in your Feast implementation? **
The entity in this Feast implementation is participant_id.
It's a unique identifier for each student or participant, defined with join_keys=['Participant_ID'].

**2.List the features stored in your FeatureView. **
The skill_gap_features FeatureView stores the following features:

Age
Degree_Year
CGPA
Gender
technical_skill_avg
soft_skill_avg
experience_index
skill_strength_avg
Industry_Expectation
industry_alignment_score

**3.Explain how one feature was calculated.**
Let's take technical_skill_avg. This feature is calculated by taking the mean (average) of 10 different technical skill scores for each participant. For example, if a participant has scores for Programming_Skill, DSA_Skill, DBMS_Skill, etc., their technical_skill_avg is the sum of these 10 scores divided by 10.

**4.What is the difference between your original dataset and the feature dataset?**
The original dataset contains all raw columns, including individual skill scores, experience counts, and the Placement_Status column. The feature dataset (feast_df) is a subset of the original data, transformed to include only the Participant_ID, the engineered features (like technical_skill_avg, experience_index, skill_strength_avg, industry_alignment_score), the target variable (placement_target), and an event_timestamp column, which is crucial for Feast to manage time-series data.

**5.What is the purpose of the offline store?**
The offline store (in this case, a Parquet file: data/skill_features.parquet) stores historical feature data. Its main purpose is to provide a large volume of data for training machine learning models. When you train a model, you typically need features from a specific point in time to prevent data leakage and ensure the model learns from past events.

**6.What is the purpose of the online store? **
The online store is used to serve the latest feature values for real-time predictions. When a model is deployed and needs to make a prediction for a new, incoming request, it retrieves the most up-to-date features from the online store. This store is optimized for low-latency reads.

**7.What is the purpose of feast apply? **
feast apply is a command-line utility that registers your feature definitions (entities, feature views, data sources) with the Feast feature store. It sets up the necessary infrastructure (like creating tables in the online store) according to your feature_definitions.py file, making your features available for use by Feast.

**8.What does materialization do?**
Materialization is the process of loading historical feature data from the offline store into the online store. For example, if you have a new Parquet file with updated features, feast materialize would take that data and push it to the online store so that the online store always has the most relevant and recent feature values for online serving.

**9.What is the advantage of retrieving features through Feast instead of manually calculating them separately during training and prediction? **
The primary advantage is consistency and avoiding training-serving skew. By using Feast, the exact same feature engineering logic and data sources are used for both model training (historical features from the offline store) and real-time inference (latest features from the online store). This ensures that the features fed to the model during training are identical in definition and calculation to those used during prediction, leading to more reliable model performance.

**10.State two limitations of your current dataset.**
Dataset LimitationsSevere Class Imbalance: Over 98% of data points show 'Placed' status while less than 2% show 'Not Placed'.
Poor Minority Prediction: Models fail to reliably spot 'Not Placed' candidates, which reduces real-world usefulness.

**11. State two ways your feature store could be improved when more curriculum and industry evidence becomes available.**
Adding granular curriculum data to a feature store replaces broad skill averages with course-specific proficiencies, alignment metrics, learning trajectories, and certification tracking.
This rich academic profile enables more precise placement predictions and personalized learning recommendations.
**Key FeaturesCourse Proficiency:** Tracks exact skill levels from specific classes.
**Alignment Metrics:** Measures how well course work matches job needs.
**Trajectory Tracking:** Shows skill growth rates and advanced course counts.
**Certification Data:** Monitors expiration dates and vendor reputations.
**Main BenefitsBetter Predictions:** Models make sharper choices for job placements.
**Targeted Help: **Identifies exact student needs for early support.


