CMPUT 301 October 12 meeting minutes:
2:30PM - 4:30PM

Guide to app architecture: https://developer.android.com/topic/architecture


- Dont write code in activity or fragment.
- UI classes should be very basic and need to call functions from different classes that handle the bulk of the functionality.
- Firebase class - 4 classes:  Ingredients, Meal plan, Recipes and Shopping list



- Use nested packages in GitHub (Cmputt13/DataLayer ) - firebase package.

- Java camel case for code and classes should be UPPER camel case.
- Fragments being used for activities 
<img width="527" alt="Screen Shot 2022-10-18 at 8 16 23 PM" src="https://user-images.githubusercontent.com/63430708/196581542-821d4d49-943a-49b4-9eb9-531b45a9558a.png">


![October-18-meeting](https://user-images.githubusercontent.com/63430708/196581410-b911a3e9-4426-481a-88b0-24d95ff9ded1.jpeg)



Attendees:

1. Samir Raza
2. Scott Gebert
3. Shiv Chopra
4. Logan Thimer
5. Ishaan Rehmani

Neville Albuquerque missed the meeting due to prior commitments

Next meeting agenda:

- Create directories and signatures for the classes
- Wrap up the skeleton for design including discussion on user login
- Assign tickets and work on implementation



JSON example for potential firebase configuration
~~~
{
    "ingredients": [
    { 
        "id": 1,
        "name": "chicken",
        "description": "long and orange",
        "photo": "path to pic"
    },
    { 
        "id": 2,
        "name": "rice",
        "description": "long and orange",
        "photo": "path to pic"
    }],

    "recipes": [
        { 
            "id": 1,
            "name": "chicken&rice",
            "instructions": "Cook chicken - mix with rice",
            "ingredints": [      
                {
                    "ingredientId": 1,
                    "quantity": 2
                },
                {
                    "ingredientId": 2,
                    "quantity": 4
                }
            ]
        }
    ],

    "ingredientStorage": [
        { 
            "id": 1,
            "bbfd": "2022-10-05",
            "quanity": 4,
            "ingredientId": 1
        },
        { 
            "id": 2,
            "bbfd": "2022-10-09",
            "quanity": 1,
            "ingredientId": 1
        },
        { 
            "id": 3,
            "bbfd": "2023-11-09",
            "quanity": 2,
            "ingredientId": 2
        }
    
    ]



}