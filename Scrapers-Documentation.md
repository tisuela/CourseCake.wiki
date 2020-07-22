CourseCake is sliced (haha get it?) into to parts -- a standalone scraper package `coursecake.scrapers`, and a web app package `coursecake.flaskapp` built on top of the scraper package.

This section will cover the usability of the standalone scraper package.

## CourseScraper `coursecake.scrapers.course_scraper`

Importing CourseScraper:
```
from coursecake.scrapers.course_scraper import CourseScraper
```

### `CourseScraper.getAllUciCourses() -> dict`

From CourseScraper, you can load all UCI courses as a dictionary of `Course`
Usage:
```
scraper = CourseScraper()
courses = scraper.getAllUCICourses()
```
Courses are loaded in chunks; it will take a minute for all courses to be collected.

### `CourseScraper.getCourses(args: dict) -> dict`

Get the latest course information (directly scraped from web) on courses fulfilling search criteria.
`args` is a `dict` in which you specify search parameters and their values. 

Here are the currently supported arguments: 

Key | Value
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

Example usage:
```
args = {
  "department': "compsci",
  "units": 4
  }

courses = scraper.getCourses(args)
```




## Course `coursecake.scrapers.course`
A `Course` object holds all information you can get on a course, accessible by attributes (ex: `Course.instructor`).
You can easily serialize a `Course` using `Course.__dict__`

`courses` is a list of `Course` objects, ad defined in `coursecake/scrapers/course.py`. From the `Course` object, you can get obtain the course's data.

Here is an example of printing some course data from `courses`
```
for course in courses:

  # This does not print out all attributes, just a select few to avoid clutter
  # see more in Course.__str__(self)
  print(course)

  # print the status of the course; if it is open, closed, full, etc.
  print(course.status)
```

To save all UCI courses into a JSON file:
```
scraper.downloadUCICourses()
```

The format of data within the JSON file is a dictionary of `Course.__dict__`, where `Course.code` are the keys.
