## What is a Course?
Here is an example response from our online Flask API endpoint
```
{
  "courses": [
    {
      "code": "01020",
      "department": "Art",
      "departmentTitle": "Art",
      "enrolled": 72,
      "instructor": "MAJOLI, M.BORNSTEIN, J.",
      "location": "VRTL REMOTE",
      "max": 160,
      "name": "Art 1A",
      "requested": 0,
      "restrictions": "",
      "school": "Claire Trevor School of the Arts",
      "status": "NewOnly",
      "time": "TBA",
      "title": "ART IN CONTEXT",
      "type": "Lec",
      "units": 4,
      "waitlisted": 0
    }
  ]
}
```

The breakdown of a course from the JSON response is analogous to the definition of a `Course` in `coursecake/scrapers/course.py`:

Key/Attribute | Value
--- | ---
"code" | String
"department" | String       
"departmentTitle" | String
"enrolled" | String
"instructor" | String
"location" | String
"max" | int
"name" | String
"requested" | int
"restrictions" | String
"school" | String
"status" | String
"time" | String
"title" | String
"type" | String
"units" | int
"waitlisted" | int




## UC Irvine -- Zot your courses easier and responsibly
The motivation of CourseCake is to make it easier to develop tools like AntPlanner and Antscoper, and promote a responsible use of WebSoc by not abusing its resources.

All of the latest scraped data is stored in a local database, which avoids congesting WebSoc and allows successful requests even when WebSoc is down.

Endpoints that do directly query WebSoc are ratelimited and follow usage rates similar to other UCI Irvine course helper wesbites.



## Installation

#### Clone repository
`git clone https://github.com/nananananate/CourseScraper`

#### Create Python virtual environment

There are a good amount of depencies for this project -- it will be good practice to use a virtual environment, albeit not necessary.

On macOS and Linux:
`python3 -m venv env`

On Windows:
`py -m venv env`
The second argument is the location to create the virtual environment. Generally, you can just create this in your project and call it env.


#### Activate virtual encironment
On macOS and Linux:
`source env/bin/activate`

On Windows Command Line:
`.\env\Scripts\activate.bat`

One Windows Powershell
`.\env\Scripts\activate.ps1`

#### Navigate to the repository folder and install packages
`pip install -r requirements.txt`





# Documentation
## RESTful API

Currently not available online. See below for deploying the Flask Web App locally.


### `/api/uci/courses/all`
Returns all UCI courses

### `/api/uci/courses/search`
Query our database for courses

Here are the supported search parameters:
Paramaeter | Value | Comments
--- | --- | ---
"code" | String | Search by course code (returns one course)
"department" | String | Search by department with matching code (See department codes on WebSoc)
"instructor" | String | Search by instructor containing this string
"units" | String or int | Search courses with matching units
"building" | String | Search by building 
"notlocation" | String | Excludes courses in buildings/room containing this string
"notinstructor" | String  | Excludes courses whos instructor contains this string
Usage:
```
/api/uci/courses/search?instructor=pattis&units=4&department=compsci

/api/uci/courses/search?notinstructor=badprof&notlocation=badlocation
```

### `/api/uci/courses/live-search`
Queries courses retrieved directly from the univerisiy's course scheduling website.
Same usage as `/api/uci/courses/search`.

Here are the supported search parameters:
Paramaeter | Value
--- | ---
"code" | String
"department" | String       
"instructor" | String
"breadth" | String
"starttime" | String (ex: 8:00am)
"endtime" | String (ex: 8:00am)
"title" | String
"units" | String or int

You must specify one of the following parameters: `code`, `department`, `instructor`, or `breadth`
