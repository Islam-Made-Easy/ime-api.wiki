# Filter Questions by Category and Subcategory.

This endpoint allows you to filter quiz questions by category and subcategory.

## Endpoint URL

    GET http://localhost:8081/api/questions/{category}/{subcategory}

## URL Parameters

* `category` (string, required): Specifies the category of questions to filter by.

* `subcategory` (string, required): Specifies the subcategory of questions to filter by.

## Responses

- `200 OK`: Returns a list of quiz questions that belong to the specified category and subcategory.

### Example Response:
* The response is a JSON object with the following properties

  ```json
  [
    {
      "id": 1,
      "question": "What is the greatest worship?",
      "question_type": "multiple-choice",
      "answers": ["the prayer", "Zakat", "unification. -- Tawheed"],
      "correct_answer": "unification. -- Tawheed",
      "event_month": "null"
    },
    // ... (more questions)
  ]

## Errors
*  `400 Bad Request`: If the provided category or subcategory parameters are missing or invalid.
*  `404 Not Found`: If there are no questions available for the specified category and subcategory.
*  `500 Internal Server Error`: If there's an issue with retrieving the questions from the server.

## Example Usage

    Request: GET /api/questions/Worship/Tawheed and Shirk

Retrieves quiz questions related to the "Worship" category and the "Tawheed and Shirk" subcategory.
