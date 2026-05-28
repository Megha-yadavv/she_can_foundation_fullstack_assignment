# She Can Foundation - Full Stack Internship Assignment

A simple Django-based contact form web application created as part of the Full Stack Development Internship Task for She Can Foundation.

## Features

* Name Field
* Email Field
* Message Field
* Submit Button
* Success message after form submission
* Built using Django

---

## Technologies Used

* Python
* Django
* HTML
* CSS

---

## Project Structure

```text
shecanfoundation/
│
├── contact/
│   ├── templates/
│   │       ├── home.html
│   │       └── success.html
│   ├── forms.py
│   ├── views.py
│   └── urls.py
│
├── SheCanFoundation/
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
├── manage.py
└── README.md
```

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/your-username/she_can_foundation_fullstack_assignment.git
```

### 2. Move Into Project Folder

```bash
cd she_can_foundation_fullstack_assignment
```

### 3. Create Virtual Environment

```bash
pipenv install django
```

### 4. Activate Virtual Environment

```bash
pipenv shell
```

### 5. Run Server

```bash
python manage.py runserver
```

---

## Open In Browser

```text
http://127.0.0.1:8000/
```

---

## Functionality

* User fills the form
* Form submits data using POST request
* Django validates form
* On successful submission, a success page is displayed

---

## Author

Megha Yadav
