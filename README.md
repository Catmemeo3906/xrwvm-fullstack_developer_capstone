# Best Cars Dealership – Full-Stack Developer Capstone

Full-stack web application for **Best Cars**, a national car retailer in the U.S. Users can browse dealership branches across the country, filter them by state, read reviews (with sentiment analysis) and, after logging in, post their own reviews.

Final capstone project of the **IBM Full Stack Software Developer** Professional Certificate (Coursera).

## Architecture

| Component | Technology | Location |
|---|---|---|
| Web app and user management | Django + SQLite | `server/djangoapp`, `server/djangoproj` |
| Front end | React (dealers, dealer details, post review, login, register) and static HTML (Home, About, Contact) | `server/frontend` |
| Dealers and reviews API | Node.js + Express + MongoDB (Docker Compose) | `server/database` |
| Sentiment analyzer | Flask + NLTK VADER on IBM Cloud Code Engine | `server/djangoapp/microservices` |
| CI | GitHub Actions (flake8 + JSHint) | `.github/workflows/main.yml` |
| Deployment | Docker + Kubernetes | `server/Dockerfile`, `server/deployment.yaml` |

## Run locally

```bash
# Dealers/reviews API
cd server/database && docker build . -t nodeapp && docker-compose up -d

# Front end
cd server/frontend && npm install && npm run build

# Django
cd server && pip install -r requirements.txt
python manage.py makemigrations && python manage.py migrate
python manage.py runserver
```
