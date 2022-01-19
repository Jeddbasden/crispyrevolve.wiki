## Users Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id | integer | not null, primary key|
|username | string | not null, unique |
|email | string | not null, unique |
| profileImg | string |
| hashedPassword | string | not null| 

## Videos Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key | 
| title | string | not null |
| videoUrl | string | not null |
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
| question | string | not null |
| choiceOne | string | not null |
| choiceTwo | string | not null |
| choiceThree | string | nullable |
| choiceFour  | string | nullable |
| totalVoted | integer | not null |

## AnswerChoices Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| pollId | integer | not null, foreign key |
| answerChoice | string | not null |

## Quiz Table

| Column Name | Data Type | Details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| videoId | integer | not null, foreign key |
| questionOne | string | not null |
| answerOne | string | not null |
| questionTwo | string | not null |
| answerTwo | string | not null |
| questionThree | string | not null |
| answerThree | string | not null |
| questionFour | string | nullable |
| answerFour | string | not null |

## AnswerChoices Table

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
| comment | string | not null |

