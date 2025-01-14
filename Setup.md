<a name="installation"></a>
## Local Installation

<a name="dependencies"></a>
### Dependencies
* Python 3.11.4
* Docker (for running local database if desired)
* PGAdmin (optional, for viewing postgres database)

<a name="setup"></a>
### Setup
1. Navigate to the directory where you want to install SatChecker and clone the repo:
```bash
git clone https://github.com/iausathub/satchecker.git
```
2. Create a virtual environment and activate it:
```bash
python3 -m venv venv
source venv/bin/activate
```
3. Install the requirements:
```bash
cd src/api
pip install -r requirements.txt
```
5. Start the API server:
```bash
export PYTHONPATH=/pathtosatchecker/satchecker/src
flask run
```
6. http://localhost:5000 should now redirect to the API documentation - actual API endpoints require a local test database to be set up.

<a name="local-database"></a>
### Local Database
The steps below are to set up the database to run in a Docker container for easier setup/cleanup, but you can use the `db.sql` file to set up the PostgreSQL database on your machine if you prefer.

You can populate the test database with the `retrieve_TLE.py` script in the `satchecker/data` directory. Since there isn't a pre-determined set of test data, it will differ for each machine but that shouldn't matter.

1. Set the environment variable for using the local database in ```.flaskenv```:
    ```bash
    LOCAL_DB=1
    ```
2. Install Docker Desktop for your OS: https://www.docker.com/products/docker-desktop (or PostgreSQL if you prefer to run it locally)
3. Open a terminal and navigate to the `setup/local_db` directory on your machine.
4. Run the following command to build the Docker image:
   ```bash
   docker build -t satchecker-db .
   ```
   If this is the first time you're setting this up, you'll also have to create a local volume for the database data so it doesn't get deleted when you stop the container:
   ```bash
   docker volume create satchecker_db_vol
   ```
5. Run the following command to start the container:

    ```bash
    docker run -d --name satchecker-db -v satchecker_db_vol:/var/lib/postgresql/data -p 5432:5432 satchecker-db
    ```
    You may have to replace the 5432 with a different port if you already have a PostgreSQL instance running on your machine (xxxx:5432).

6. Run the retrieve_TLE.py script in both modes to populate the database with supplemental and general TLE data:

   ```bash
   python retrieve_TLE.py -m gp -s localhost -p 5432 -d postgres -u postgres -pw sat123 -sc celestrak
   ```

   ```bash
   python retrieve_TLE.py -m sup -s localhost -p 5432 -d postgres -u postgres -pw sat123 -sc celestrak
    ```

7. You can now connect to the database using your preferred PostgreSQL client to verify the data was loaded correctly. If you changed any of the database setup fields, you'll have to update them in `utils.py` in the SatChecker code to match.
8. Sample request to test the database connection:
    ```bash
    http://localhost:5000/ephemeris/name/?name=STARLINK-1600&latitude=40.1106&longitude=-88.2073&elevation=222&julian_date=2460000.1
    ```

## Celery/Redis setup 
### under construction
1. Install Redis w/ default settings.
2. pip install Celery
3. from api directory `celery -A satchecker.celery worker --loglevel INFO`