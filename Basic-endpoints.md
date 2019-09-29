ALL OUR BASIC CRUD ENDPOINTS ARE IN THE `/api/basic` PATH

For now we have following tabels:

authorities

grade

image

investition

place

users


EXAMPLE APPLIES FOR ALL TABLES:

for investition**s**:

`POST /api/basic/investitions //add new investition`

`GET /api/basic/investitions  //read list of investitions`

`GET /api/basic/investitions /{investitionId} //read a single investition`

`PUT /api/basic/investitions /{investitionId} //update a single investition`

`DELETE /api/basic/investitions /{investitionId} //delete a single investition`


SORTING

FOR NON EXISTING IN OUR DATABASE employee(firstName, lastName, email) TABLE

sort by lastName (ascending is default): `/api/basic/employees?sort=lastName`

sort by firstName descending: `/api/basic/employees?sort=firstName,desc`

sort by first firstName next lastName, ascending:

 `/api/basic/employees?sort=firstName,lastName,asc`
