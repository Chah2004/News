# 📰 News-Fusion

**News-Fusion** is a Django-based **News Aggregator Web Application** that collects and displays news articles from multiple news sources using external APIs.

The application provides users with a simple and personalized news-reading experience by allowing them to **search for specific news articles**, apply filters such as **language, category, and sorting**, and browse the latest news from different sources.

It also includes user authentication, reviews, support, and other features to provide a complete web application experience.

---

## ✨ Features

### 📰 News Aggregation

* Fetches news articles from multiple news APIs.
* Displays the latest and categorized news.
* Combines news from different sources in one platform.

### 🔍 Search & Filters

* Search for news articles using specific keywords.
* Filter news based on:

  * Language
  * Category
  * Sort-by options
* Provides a more personalized news browsing experience.

### 👤 User Authentication

* User registration and login.
* Email verification using OTP.
* Forgot password functionality.
* Restricted access to certain features for logged-in users.

### ⭐ Reviews & Feedback

* Logged-in users can submit reviews.
* Reviews are stored in the database along with the user's email.
* User reviews are displayed dynamically on the **About Us** page.

### 📩 Support

* Dedicated support page for users to submit:

  * Queries
  * Problems
  * Requests for assistance
* Support messages are stored in the database for further processing.

### ⚠️ Error Handling

* Handles API-related errors and other possible issues.
* Provides appropriate feedback to users when something goes wrong.

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap

### Backend

* Python
* Django 5.0

### Database

* SQLite

### APIs

* [NewsAPI](https://newsapi.org/)
* [NewsData.io](https://newsdata.io/)
* [Currents API](https://currentsapi.services/)

### Development Tools

* Anaconda Prompt
* Sublime Text Editor

---

## 📁 Project Structure

```text
News/
│
├── generator/          # Python files for news generation/API logic
├── statics/            # CSS, JavaScript, images and other static files
├── templates/          # Django HTML templates
├── News/               # Main Django project/app files
├── db.sqlite3          # SQLite database
├── manage.py           # Django project management utility
└── README.md           # Project documentation
```

> The exact structure may vary depending on the version of the project.

---

## ⚙️ Installation & Setup

### 📌 Prerequisites

Make sure the following are installed on your system:

* **Python 3.x**
* **Django**
* **Anaconda** *(optional, but recommended if using Anaconda Prompt)*
* Internet connection for accessing the news APIs

### 🚀 Steps to Run the Project

#### 1. Clone the Repository

```bash
git clone https://github.com/Chah2004/News.git
```

#### 2. Navigate to the Project Folder

```bash
cd News
```

#### 3. Install Django

```bash
pip install django
```

#### 4. Install the Required API Packages

```bash
pip install newsapi-python
pip install newsdataapi
```

#### 5. Run the Django Development Server

```bash
python manage.py runserver
```

#### 6. Open the Website

After successfully starting the server, you should see an address similar to:

```text
http://127.0.0.1:8000/
```

Open the address in your browser to access **News-Fusion**.

---

## 🔑 API Configuration

News-Fusion uses multiple external APIs to retrieve news articles:

* **NewsAPI** – News articles and headlines
* **NewsData.io** – Additional news sources and filtering
* **Currents API** – News and article data

API availability and functionality depend on the limits and features provided by each service.

> If the project requires API keys, configure your keys according to the API provider's requirements before running the application.

---

## 🔐 User Access Control

Some features are available only to authenticated users.

Restricted features include:

* News search
* News filters
* Support
* Reviews

This prevents unauthorized users from accessing functionality that requires user authentication.

---

## 📊 Database

The project uses **SQLite**, Django's built-in database option.

The database is used for storing application-related information such as:

* User information
* Reviews and feedback
* Support queries
* Other application data

---

## ⚠️ Project Limitations & Risks

### API Limitations

Free versions of external news APIs may have limitations on requests, filtering options, article content, or available images. Some advanced functionality may require paid API plans.

### Dependency on External APIs

The application depends on external news services. Changes, downtime, or API restrictions may affect the availability of news articles.

### Response Time

API response time may vary depending on the external services, network conditions, traffic, and the amount of data being requested.

### Data Handling

User-generated information such as reviews and support messages needs to be handled properly to maintain the consistency and reliability of the application.

---

## 📚 References & Resources

* [NewsAPI Documentation](https://newsapi.org/docs?utm_source=chatgpt.com)
* [NewsData.io Documentation](https://newsdata.io/documentation?utm_source=chatgpt.com)
* [Currents API Documentation](https://currentsapi.services/en/docs/?utm_source=chatgpt.com)
* [Django Documentation](https://docs.djangoproject.com/en/5.0/?utm_source=chatgpt.com)

---

## 🎯 Project Purpose

News-Fusion was developed to demonstrate the practical implementation of:

* Django web development
* REST API integration
* Multiple API data sources
* Dynamic news aggregation
* Search and filtering
* User authentication
* OTP-based email verification
* Database operations using SQLite
* User reviews and feedback
* Support functionality
* Frontend development using HTML, CSS, JavaScript, and Bootstrap

---

## 🔮 Future Improvements

Possible future enhancements include:

* Personalized news recommendations
* More news sources and APIs
* Advanced search functionality
* Improved API caching
* Bookmark/save articles
* Social media sharing
* Dark mode
* Better performance and loading speed
* Deployment to a cloud platform
