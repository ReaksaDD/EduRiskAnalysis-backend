# EduRisk Analytics Backend API

Lab 08 to 10 FastAPI backend for EduRisk Analytics. It provides student records and dashboard summaries.

## Tools

- Python
- FastAPI
- Uvicorn
- Swagger UI

## How to Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

- API: http://127.0.0.1:8000
- Swagger docs: http://127.0.0.1:8000/docs

## Endpoints

| Method | Endpoint                 | Description                            |
| ------ | ------------------------ | -------------------------------------- |
| GET    | `/`                      | API home information                   |
| GET    | `/students`              | Get all students                       |
| GET    | `/summary`               | Get dashboard summary                  |
| GET    | `/students/{student_id}` | Get one student by ID                  |
| GET    | `/courses/{course_name}` | Get students by course                 |
| GET    | `/filter-students`       | Filter students using query parameters |

## Example Query URLs

```text
/filter-students?course=Python
/filter-students?risk_level=High%20Risk
/filter-students?course=Web%20App&risk_level=High%20Risk
```

## Lab 09 Update: Pydantic Schemas and Validation

| Method | Endpoint      | Description                             |
| ------ | ------------- | --------------------------------------- |
| POST   | `/risk-check` | Validate input and return a risk result |

### Request Body Example

```json
{
  "student_name": "Sok Dara",
  "course": "Web App",
  "score": 85,
  "attendance": 90,
  "study_hours": 12,
  "notes": "Optional note"
}
```

### Validation Rules

| Field          | Type           | Rule                |
| -------------- | -------------- | ------------------- |
| `student_name` | string         | required, not empty |
| `course`       | string         | required, not empty |
| `score`        | integer        | 0 to 100            |
| `attendance`   | integer        | 0 to 100            |
| `study_hours`  | integer        | 0 or greater        |
| `notes`        | string or null | optional            |

### Risk Rules

- High Risk: score < 60 OR attendance < 70
- Medium Risk: score < 75 OR attendance < 80
- Low Risk: otherwise

## Lab 10 Update: Database Integration

This backend now stores students in a SQLite database (`edurisk.db`) using SQLAlchemy.

| Method | Endpoint                    | Description                         |
| ------ | --------------------------- | ----------------------------------- |
| GET    | `/db/students`              | Read all students from the database |
| GET    | `/db/students/{student_id}` | Read one student from the database  |
| POST   | `/db/students`              | Add a new student                   |

### New Student Request Body

```json
{
  "student_id": "S006",
  "student_name": "Srey Neang",
  "course": "Web App",
  "score": 78,
  "attendance": 82,
  "study_hours": 9,
  "risk_level": "Low Risk"
}
```

### Validation Rules

| Field          | Type    | Rule                |
| -------------- | ------- | ------------------- |
| `student_id`   | string  | required, unique    |
| `student_name` | string  | required, not empty |
| `course`       | string  | required, not empty |
| `score`        | integer | 0 to 100            |
| `attendance`   | integer | 0 to 100            |
| `study_hours`  | integer | 0 or greater        |
| `risk_level`   | string  | required, not empty |
