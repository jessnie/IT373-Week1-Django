# Reflection on Setting Up the Django Environment

Working on my Django project was both exciting and challenging. One of the first hurdles I faced was ensuring that Python was properly installed and compatible with Django. I initially tried running `manage.py` without activating my virtual environment, which caused errors because Django was not recognized. From this, I learned that activating the `.venv` is essential before running any Django commands.

Another challenge was organizing the project structure and setting up templates. At first, Django could not find my templates, resulting in `TemplateDoesNotExist` errors. I discovered that the templates folder must be correctly placed in the project root, and paths in the views must match exactly. Configuring URLs and linking them to the correct views also took some trial and error, but referencing the documentation helped me solve these issues.

Lastly, I had to push my project to GitHub. Learning how to use `git add`, `git commit`, and `git push` properly was new to me, but it was satisfying to see all my work appear in the repository. Overall, these challenges helped me understand the importance of a proper development environment, folder structure, and version control in Django projects.
