# Netflix Users Data Analysis


## 📊 Project Overview

This project performs an exploratory data analysis (EDA) on a Netflix users dataset containing 25,000 user records. The analysis examines user behavior patterns, subscription preferences, genre popularity, and demographic trends to uncover actionable insights about Netflix's user base.

## 🎯 Objectives

- Analyze watch time patterns across different countries
- Identify subscription type preferences by demographic segments
- Determine popular genres across different user groups
- Examine engagement patterns by age generation
- Provide data-driven recommendations for business strategy

## 📁 Dataset

**Source:** [Netflix Users Database on Kaggle](https://www.kaggle.com/datasets/smayanj/netflix-users-database)

**Size:** 25,000 rows × 8 columns

**Features:**
- `User_ID` - Unique user identifier
- `Name` - User name
- `Age` - User age
- `Country` - User's country of residence
- `Subscription_Type` - Premium, Standard, or Basic
- `Watch_Time_Hours` - Total hours watched
- `Favorite_Genre` - User's preferred genre
- `Last_Login` - Date of last login

## 🔧 Technologies Used

- **Python 3.9+** - Core programming language
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical operations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization

## 📈 Key Findings

### 1. Geographic Distribution
- **France, USA, and UK** have the highest average watch times
- Watch time is relatively evenly distributed across countries

### 2. Subscription Patterns
- **Premium** is the most popular plan (45-50% of users)
- **Standard** follows with 30-35% adoption
- **Basic** has the lowest adoption rate (15-20%)

### 3. Genre Preferences
- **Drama** is consistently the top genre across all subscription tiers
- **Action** and **Documentary** are strong second choices
- Genre preferences vary slightly by age group

### 4. Demographic Insights
| Generation | Age Range | Share of Users | Top Genre | Preferred Plan |
|------------|-----------|----------------|-----------|----------------|
| Gen Z | ≤25 | 35-40% | Action | Premium |
| Millennials | 26-40 | 30-35% | Drama | Premium |
| Gen X | 41-56 | 15-20% | Documentary | Balanced |
| Baby Boomers | 57+ | 10-15% | Drama | Basic |

### 5. User Engagement
- **Younger generations** (Gen Z & Millennials) account for ~75% of active users
- Users under 40 show significantly higher engagement levels
- Engagement drops notably after age 56

## 📊 Visualizations

The notebook includes the following visualizations:

1. Top 3 countries by average watch time
2. Subscription type distribution by country
3. Genre preferences by subscription type
4. User distribution by age generation
5. Watch time distribution by age group
6. Active user distribution by generation
7. Subscription preferences across generations

## 🚀 How to Run

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn