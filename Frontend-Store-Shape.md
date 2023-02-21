## FullOfMemory Store Shape:

```js
store = {
    session: {
      user:{}
    },
    questions: {
      allQuestions: {
        [questionId]: {
            questionData,
        },
      },
      singleQuestion: {
        questionData,
        User: {
            userData,
        },
      },
    },

    answers: {
      answerId: {
        answerData,
        User: {
            userData,
        },
      },
    },

    userProfile:{

      questions:{
        [questionId]: {
            questionData,
        },
      }
      answers:{
        [answerId]: {
            answerData,
        },
      }
    }

};

```