# link
http://www.code-brew.com/projects/mandy/public/api/users/login

# parameters
* email
* password

# response if failed
{
    "success": 0,
    "msg": "The password field is required."
}

# response if succeed
{
    "success": 1,
    "msg": "Login successful!",
    "users_details": {
        "users_id": "73",
        "token": "QJDO4lCNj2tlBQa2oChQuK1qLsXTKgpN",
        "fb_id": "",
        "email": "isha@gmail.com",
        "u_image": "http://www.code-brew.com/projects/mandy/public/uploads/images/user_5817669e01e632b/jpg",
        "firstname": "isha",
        "lastname": "sharma",
        "phone": "9888888888",
        "dob": "1994-12-07",
        "gender": "f",
        "apn_id": "0",
        "reg_id": "0",
        "device_id": "0"
    },
    "all_restaurants": []
}