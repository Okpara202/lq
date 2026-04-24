# Simple Quiz App

A lightweight, interactive quiz application focused on Anatomy and Human Biology. This project demonstrates clean HTML, CSS, and vanilla JavaScript implementation with a state-based architecture for tracking user progress.

## Overview

This quiz application presents users with multiple-choice questions on anatomy topics. The application features a clean dark-themed interface with intuitive navigation and real-time score tracking.

## Features

- **20 Anatomy Questions**: Covers topics including tissue biology, body cavities, skeletal system, nervous system, embryology, and sensory organs
- **Randomized Answer Options**: Answer choices are shuffled for each question to prevent pattern memorization
- **Real-time Score Tracking**: Displays current score and progress throughout the quiz
- **Navigation Controls**: Move between questions with Previous and Next buttons
- **Answer Review**: Users can change their answers before submitting the quiz
- **Performance Grading**: Final score includes a qualitative remark (Poor, Fair, Good, Excellent)
- **Retake Capability**: Option to restart the quiz with reset scores and states

### Flexible Question Navigation

A key design feature of this quiz is that it allows you to answer the next question even if you have not answered the previous one. This was intentionally implemented to mimic real-world testing situations where:

- You may want to skip difficult questions and return to them later
- Time constraints might force you to move forward without committing to an answer
- You prefer to answer easier questions first before tackling complex ones

The scoring system only counts questions that have been explicitly answered, so unanswered questions do not affect your final score.

## File Structure

```
LQ/
├── index.html      # Main HTML structure
├── style.css       # Styling and responsive design
├── script.js       # Quiz logic and state management
└── README.md       # Project documentation
```

## How to Use

1. Open `index.html` in any modern web browser
2. Click the "Start Quiz" button to begin
3. Select your answer by clicking on one of the four option buttons
4. Use the "Next" button to proceed to the following question (you can skip without answering)
5. Use the "Previous" button to review or change earlier answers
6. Click "Submit" on the final question to see your results
7. Click "Retake Quiz" to start over with a fresh attempt

## Technical Implementation

### State Management

The quiz uses a state array to track each question:

```javascript
states = [
  {
    questionAnswered: boolean,
    previousChoice: boolean | null,
    lastChoice: HTMLElement | null,
    userChoice: HTMLElement | null
  }
]
```

This allows the application to:
- Track whether a question has been answered
- Handle answer changes and adjust the score accordingly
- Restore the selected answer when navigating back to a previous question

### Scoring Logic

- Correct answers add 1 point to the score
- Changing from a correct to incorrect answer subtracts 1 point
- Changing from incorrect to correct answer adds 1 point
- Unanswered questions contribute 0 points

### UI Design

- Dark theme with green accent colors
- Responsive layout that centers on all screen sizes
- Visual feedback for selected answers (green border)
- Color-coded performance remarks (red for Poor, yellow for Fair, green for Good/Excellent)

## Question Topics

The quiz covers the following anatomy subjects:

1. Tissue definitions and functions
2. Body cavities and anatomical terminology
3. Directional terms (rostral, anterior, posterior, etc.)
4. Skeletal system (bones, joints)
5. Skin layers and structures
6. Organ systems (pancreas, gallbladder, etc.)
7. Nervous system anatomy (brain, nerves, embryonic development)
8. Sensory organs (eye, ear)
9. Brain waves and sleep cycles

## Browser Compatibility

Works in all modern browsers that support:
- ES6 JavaScript features
- CSS Flexbox
- CSS Custom Properties

## Future Enhancements

Potential improvements could include:
- Timer functionality for timed quizzes
- Question category filtering
- Local storage for saving progress
- Additional question sets or categories
- Sound effects for correct/incorrect answers
- Animated transitions between questions

## Author

Favour Okpara

## License

This project is open source and available for personal or educational use.
