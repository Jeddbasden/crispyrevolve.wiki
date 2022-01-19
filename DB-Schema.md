## Users Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id | integer | not null, primary key|
|username | string | not null, unique |
|email | string | not null, unique |
| profileImg | string | nullable|
| backgroundimg | string | nullable |
| hashedPassword | string | not null| 

## Videos Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key | 
| title | string(50) | not null |
| videoUrl | string(250) | not null |
| description | string(500) | nullable|
| imgUrl | string | nullable | 

## Likes Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| videoId | integer | not null, foreign key |

## Polls Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| videoId | integer | not null, foreign key |
| question | string(255) | not null |
| choiceOne | string(255) | not null |
| choiceTwo | string(255) | not null |
| choiceThree | string(255) | nullable |
| choiceFour  | string(255) | nullable |
| totalVoted | integer | not null |

## AnsweredPolls Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| pollId | integer | not null, foreign key |
| answerChoice(255) | string | not null |

## Quiz Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| videoId | integer | not null, foreign key |
| questionOne(255) | string | not null |
| answerOne(255) | string | not null |
| questionTwo(255) | string | not null |
| answerTwo(255) | string | not null |
| questionThree(255) | string | not null |
| answerThree(255) | string | not null |
| questionFour(255) | string | nullable |
| answerFour(255) | string | not null |

## AnsweredQuizzes Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| quizId | integer | not null, foreign key |
| score | string | not null |

## Comments Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| videoId | integer | not null, foreign key |
| comment | string(255) | not null |

