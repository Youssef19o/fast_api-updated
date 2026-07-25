# FastAPI Blog

A simple blog application built with **FastAPI** and **Jinja2** templates, serving server-rendered HTML pages alongside a lightweight JSON API.

## Features

- Server-rendered blog homepage using Jinja2 templates
- Static file serving (CSS, JS, icons, profile images)
- JSON API endpoint for retrieving blog posts
- Hot-reload development server via `fastapi dev`

## Tech Stack

- [FastAPI](https://fastapi.tiangolo.com/) — web framework
- [Jinja2](https://jinja.palletsprojects.com/) — HTML templating
- [Uvicorn](https://www.uvicorn.org/) — ASGI server

## Project Structure

```
fastapi_blog/
├── Static/
│   ├── css/
│   ├── icons/
│   ├── js/
│   └── profile_pics/
├── Templates/
│   ├── layout.html
│   └── home.html
├── test.py              # Application entry point
├── requirements.txt      # Python dependencies
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.13+

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/Youssef19o/fast_api-blog.git
   cd fast_api-blog
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv .venv
   .venv\Scripts\activate      # Windows
   source .venv/bin/activate   # macOS/Linux
   ```

3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

### Running the app

```bash
fastapi dev test.py
```

The app will be available at:
- **App:** http://127.0.0.1:8000
- **API docs:** http://127.0.0.1:8000/docs

## API Endpoints

| Method | Endpoint      | Description                  |
|--------|---------------|-------------------------------|
| GET    | `/`           | Renders the blog homepage    |
| GET    | `/api/posts`  | Returns all posts as JSON    |

## License

This project is open source and available under the [MIT License](LICENSE).
