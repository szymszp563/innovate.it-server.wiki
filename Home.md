Welcome to the innovate.it-server wiki!

**Check connection:**
`GET /api/hello` -> returns `"Hello world"`

**Registration:**
`POST /auth/registration` with body:

`{String username,`

`String password,`

`String authority}`

**Add investition;**  `POST /api/investition` with request body:

`{`

     `"title": "title",`


    `"description": "desc",`


    `"images": [{ "name": "name",`


    `"data": "data"}],`


    `"creator": "creator"`

`}`

**Get image ids list for investition:**
`GET /urls/images` with body:
`{`
    `id: 2`
`}`

**Get image data and name:**
`GET /urls/image/{id}`
reutrns json with string name and string data

