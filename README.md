
## Mood Based Music Recommender

This is an AI powered web application that tailors music suggestions to your mood. By combining the Gemini LLM with the Spotify Web API, the app transforms simple mood descriptions into meaningful song recommendations.




## Screenshots

![App Screenshot](https://via.placeholder.com/468x300?text=App+Screenshot+Here)


## Tech Stack

**Frontend:** React, Vite, CSS  
**Backend:** Flask (Python)  
**Database:** PostgreSQL (Supabase)  
**APIs:** Spotify Web API  
**LLM:** Gemini LLM    
**Auth:** JWT (Flask-JWT-Extended)  
**Other Tools:** Node.js, npm, pip 

## Features

**Mood-to-Music with Gemini LLM:** Transforms natural language mood prompts into optimised Spotify search queries.

**Spotify Integration:** Displays top 5 recommended songs with their title, artist, album cover, and Spotify link using the Spotify Web API.

**Secure Authentication:** User signup & login with JWT tokens and bcrypt password hashing.

**Favorites Songs:** Add, view, and delete favorite tracks linked to each user account.

**Database:** Persistent storage of users' information and their favorite tracks via SQLAlchemy ORM, PostgreSQL, and Supabase.

## Environment Variables

To run this project, you will need to add the following environment variables to your .env file

`SPOTIFY_CLIENT_ID` = your_spotify_client_id

`SPOTIFY_CLIENT_SECRET` = your_spotify_client_secret

`GEMINI_API_KEY` = your_gemini_api_key

`SUPABASE_DB_URL` = your_supabase_url

`FLASK_SECRET_KEY` = your_jwt_secret



## Getting Started

**1. Clone the project**

```bash
  git clone https://github.com/AffafArif/music-recommender.git
```

Go to the project directory

```bash
  cd music
```
**2. Backend Setup (Flask)**

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
```
Install dependencies:

```bash
  pip install -r requirements.txt
```

Create a .env file and add all your secrets. (See Environment Variables section above)

Run the backend server:
```bash
  python app.py || flask run
```
**3. Frontend Setup (React + Vite)**

Install dependencies

```bash
  npm install
```

Start the server

```bash
  npm run dev
```


## Usage.
**1.** Sign up for an account.  
**2.** Log in with your credentials.  
**3.** Enter your mood in the input box.  
**4.** Explore the recommended songs.  
**5.** Add songs to your favorites for later.



## Authors

- [@AffafArif](https://www.github.com/AffafArif)

