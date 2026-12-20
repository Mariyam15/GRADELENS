# GradeLens - Student Marks Predictor

A small AI-based data science tool for students. It predicts your final grade, tells you what you need to reach the grade you want, plans your study hours for the final exam, and tracks your study time.

## Pages

The app has four pages. You move between them with the menu at the top.

1. **Predict.** Enter the course, credit hours, study hours per week, attendance, and each assessment with its weightage and score. Leave the score blank if it is not done yet. The app shows the predicted final percentage and grade. It also shows what average you need on the remaining work to reach your target grade.
2. **Final plan.** Pick which assessment is your final and the exam date. It calculates the score you need on the final, the study hours per week and per day, and the total hours until the exam. One button sets this as your weekly goal.
3. **Study tracker.** A timer to log study sessions (you can also add minutes by hand). It shows hours today, hours this week against your weekly goal, a day streak, and a 7-day chart. There is also a checklist of final exam topics with a completion bar and hours per topic.
4. **What-if.** Sliders for study hours, attendance and the score on remaining work. The predicted grade updates live so you can test a plan.

Your data is saved in the browser (localStorage), so it is still there when you reopen the page.

## How the AI part works

There is a small linear regression model, written from scratch and trained in the browser when the page loads (gradient descent, 500 samples). It predicts the average score a student will get on the remaining assessments from:

- average % so far
- study hours per credit hour per week
- attendance %

Final grade = marks already earned + (remaining weightage x predicted score).

The goal and final-plan features run the model backwards. The code tries study hours from 0 to 40 per week and picks the smallest value whose predicted score meets the score needed.

**Note:** the training data is synthetic (random numbers with a fixed seed), because this is a demo project. The model shows the idea but it is not trained on real student records. The grade scale (A = 85+, A- = 80+, and so on) is an assumption and can be changed in the `SCALE` array in `index.html`.

## Setup

No installation needed.

1. Clone the repo: `git clone https://github.com/Mariyam15/<repo-name>.git`
2. Open `index.html` in any browser.

Internet is only used for the Google Fonts. Without it the app uses system fonts.

## Files

- `index.html` - the whole app (HTML, CSS, JavaScript)
- `README.md` - this file

## Tech

HTML, CSS, vanilla JavaScript, localStorage. No libraries.

## Author

Mariyam, BS Artificial Intelligence, ITU Lahore
