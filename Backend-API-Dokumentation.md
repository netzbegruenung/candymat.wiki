# API Dokumention

## Kandidaten
`GET` `/kandidaten`:
Get all candidates

`POST` `/kandidatan`:
Create a new candidate

`GET` `/kandidaten/<id>`:
Get the candidate with the id `<id>`.

`PUT` `/kandidasten/<id>`:
Alter information of the candidate with id `<id>`.

## Kategorien
`GET` `/kategorien`:
Get all question categories.

`POST` `/kategorien`:
Create a new question category.

`GET` `/kategorien/<id>`:
Get the category with id `<id>`.

`PUT` `/kategorien/<id>`:
Alter category with id `<id>`.

## Fragen
`GET` `/fragen`:
Get all questions.

`POST` `/fragen`:
Create a new question.

`GET` `/fragen/<id>`:
Get the question with the id `<id>`.

`PUT` `/fragen/<id>`:
Alter information of the question with id `<id>`.

## Antworten
`GET` `/kandidaten/<id>/antworten`:
Get all answers of candidate with id `<id>`.

`POST` `/kandidaten/<id>/antworten`:
Create a new answer for candidate with id `<id>`.

`GET` `/kandidaten/<id1>/antworten/<id2>`: 
Get the answer to question with id `<id2>` of candidate with the id `<id1>`.

`PUT` `/kandidaten/<id1>/antworten/<id2>`: 
Alter the answer to question with id `<id2>` of candidate with id `<id1>`.