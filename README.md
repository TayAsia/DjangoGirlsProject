# Django Girls Blog Submission

This project contains a fully connected Django app with:
- `blog` app (models, views, templates)
- URLs routing from `mysite/urls.py` to `blog/urls.py`
- A `Post` model for blog posts
- `post_list.html` template to display posts

Note: Django cannot be run on the submission system, so the code cannot be executed there. 
To see the blog in action, run it locally:

1. Create a virtual environment and install Django:
   ```
   python -m venv myvenv
   source myvenv/bin/activate  # or myvenv\Scripts\activate on Windows
   pip install django
   ```
2. Make migrations:
   ```
   python manage.py makemigrations
   python manage.py migrate
   ```
3. Create a superuser:
   ```
   python manage.py createsuperuser
   ```
4. Run the server:
   ```
   python manage.py runserver
   ```
5. Visit `http://127.0.0.1:8000/` to see the blog.
