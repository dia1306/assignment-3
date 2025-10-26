# Casestudy 2 - Employee App Backend

This is the Node.js/Express backend for the employee management application.

## How to Run

1.  **Install dependencies:**
    ```bash
    npm install
    ```

2.  **Create the environment file:**
    Create a file named `.env` in this folder.

3.  **Add the database connection string:**
    Paste the following line into your `.env` file. This connects to the live MongoDB Atlas database.

    ```
    MONGODB_URI="mongodb+srv://diyajoy2006_db_user:V00gsVOYD1xR0pLJ@cluster0.bybfest.mongodb.net/empdb?appName=Cluster0"
    ```

4.  **Run the server:**
    ```bash
    node app.js
    ```

The server will start on `http://localhost:3000`. You can view the app in your browser at that address.