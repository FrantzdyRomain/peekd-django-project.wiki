To get this project to run you must know how to set up the web framework [Django](https://www.djangoproject.com/)

**to test API calls using cURL(not secured)**
### --Add Item
`curl --dump-header - -H `
`"Content-Type: application/json" -X POST --data '{"created_date": "T2015-02-26T00:17:20", "description": "BAngo Post", "image": "/media/items/None/flatpageadmin_1.png", "name": "Another Post", "user": null, "price":"10.5000"}' http://localhost:8000/api/v1/items/`

### --Add User
`curl --dump-header - -H "Content-Type: application/json" -X POST --data '{"date_joined": "2013-03-02T01:20:21.260484", "email": "frank@email.com", "last_login": "/2015-03-02T01:20:21.260458", "password": "abc", "username": "POST"}' http://localhost:8000/api/v1/user/`
`Template Dictionary`
`{"created_date": "T2013-02-26T00:17:20", "description": “test Post", "image": "/media/items/None/flatpageadmin_1.png", "name": "Another Post", "user": "null", "price":"10.5000"}`