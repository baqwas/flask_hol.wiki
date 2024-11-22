Create a project directory and enter it:
```
$ mkdir flask-tutorial  
$ cd flask-tutorial  
```

You should use a **virtual environment** for this tutorial. The Python package [venv](https://docs.python.org/3/library/venv.html) will manage this mode of operation. Then follow the [installation instructions](https://flask.palletsprojects.com/en/stable/installation/) to set up a Python virtual environment and install Flask for your project.

The tutorial will assume you’re working from the _flask-tutorial_ directory from now on. The file names at the top of each code block are relative to this directory.

A Flask application can be as simple as a single file.  
For example, hello.py  
```
from flask import Flask

app = Flask(__name__)


@app.route('/')
def hello():
    return 'Hello, World!'
```

However, as a project gets bigger, it becomes overwhelming to keep all the code in one file. Python projects use packages to organize code into multiple modules that can be imported where needed, and the tutorial will do this as well.

The project directory will contain:

* _flaskr_/, a Python package folder containing your application code and files, **note** the trailing '_/_' character for the folder examples  
* _tests_/, a directory containing test modules  
* ._venv_/, a Python virtual environment where Flask and other dependencies are installed 
* _instance_/, where supporting files such sqlite are built  
* Installation files telling Python how to install your project
* Version control config, such as [git](https://git-scm.com/). Version control, for all projects, is highly desirable and strongly recommended  
* Other project files that ensure from continuous refinement and development  

Towards the end of the project, the layout will be similar to the following structure:  

/home/user/Projects/flask-tutorial  
├── flaskr/  
│   ├── __init__.py  
│   ├── db.py  
│   ├── schema.sql  
│   ├── auth.py  
│   ├── blog.py  
│   ├── templates/  
│   │   ├── base.html  
│   │   ├── auth/  
│   │   │   ├── login.html  
│   │   │   └── register.html  
│   │   └── blog/  
│   │       ├── create.html  
│   │       ├── index.html  
│   │       └── update.html  
│   └── static/  
│       └── style.css  
├── tests/  
│   ├── conftest.py  
│   ├── data.sql  
│   ├── test_factory.py  
│   ├── test_db.py  
│   ├── test_auth.py  
│   └── test_blog.py  
├── .venv/  
├── pyproject.toml  
└── MANIFEST.in  

If you are using version control, there are some files that are generated while running your project that should not be upgraded to the repository. There may be other files based on the editor you use. In general, ignore files that you didn’t write. For example, when using **git** you can record the filename or file type extension in the file _.gitignore_. This file can be pre-seeded by **git** if you specify your preferred build language, _e.g._, Python or C++.  
```
.venv/

*.pyc
__pycache__/

instance/

.pytest_cache/
.coverage
htmlcov/

dist/
build/
*.egg-info/  
```
Some of these records may already exist in your .gitignore file if you let GitHub create a Python based repository for your use.