# Can Ingredients Predict Sentiment in Food Recipes?

---

## ⭐ Motivation / Purpose
Digital media exposure, including social networking and online recipe platforms, can influence dietary choices by highlighting trends, popular ingredients, and user-generated recommendations. These exposures impact what individuals perceive as desirable or normative foods. This project aims to investigate how ingredients, nutritional content, and sentiment in online recipes relate to recipe popularity, providing insights into potential digital media influences on taste preferences.

---

## 🍗 Methods

### Data Collection and Manipulation
- Recipe ingredients, macronutrients, and reviews were scraped and collected from a popular online recipe-sharing platform, [Allrecipes.com](https://www.allrecipes.com/).  
- Sentiment scores were calculated with the textblob model in Python.

### Regression Analysis: Do individual ingredients or ingredient-pairs have a significant impact on sentiment?
- **Individual Ingredients:** Linear regression models were used to evaluate the association between the presence of specific ingredients and user sentiment.  
- **Ingredient Pairs:** Pairwise regression analyses were performed to examine interactions between commonly co-occurring ingredients on sentiment.

### GAM Regression Model: Does nutritional content have a significant impact on user sentiment or recipe popularity?
- A Generalized Additive Model (GAM) was applied to examine the relationships between nutritional content (carbohydrates, fats, protein, calories) and both sentiment and popularity metrics.  
- This approach allowed non-linear effects of nutritional components on user sentiment and recipe popularity to be captured.
  
---

## ✅ Main Takeaways
1. Significance in sentiment was more strongly observed in ingredient pairs than in individual ingredients.
2. Positive sentiment was observed for commonly used baking ingredients (eg. lemon-sugar), while spicy ingredients were associated with negative sentiment (eg. black pepper-chilli).
3. Recipe popularity (number of comments) was primarily influenced by carbohydrate content, while sentiment (review sentiment) was affected by fat content.
4. The number of calories and protein content showed less impact on sentiment and popularity, suggesting that specific macronutrients (carbs and fats) have a stronger role in shaping user preferences.   

---
