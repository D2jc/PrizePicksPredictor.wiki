## Contents
- [Installation](#installation)
- [Scraping](#scraping)

---

## Prerequisites

Before starting, ensure you have the following installed:

- **Python** 3.8 or higher
- **pip** (Python package installer)
- **PostgreSQL** 16

---

## Installation

### 1. Clone the Repository
Clone the repository from GitHub:
```bash
git clone https://github.com/m1nce/prize-harvest.git

2. Navigate to the Project Directory

Navigate into the project directory:

bash

cd prize-harvest

3. Install Necessary Python Packages

Install the required packages in any Python or Conda environment of your choice:

bash

pip install -r /path/to/requirements.txt

4. Install ChromeDriver

You’ll need ChromeDriver (the Chrome browser driver) for scraping.

    Download ChromeDriver from here.
    Unzip the downloaded file and move the chromedriver executable to /usr/local/bin.

Scraping
.env Configuration

To manage sensitive information, create a .env file in the home directory with the following structure:

plaintext

API_KEY=<YOUR API KEY>
DB_USER=postgres
DB_PASS=postgres
DB_HOST=localhost
DB_PORT=5432

    Note: The .env file is specified in .gitignore, so your credentials are protected.

Database Setup

    Create the Database

    In the db_manager directory, run:

    bash

cd db_manager
python3 create_db.py

Scrape Data from the API

In the box_score directory, configure the script permissions and run it:

bash

cd box_score
chmod +x run_box_scores.sh
./run_box_scores.sh -s <first_season> -e <last_season> -w <num_workers>

    -s <first_season>: Specify the first season to scrape (e.g., 2023).
    -e <last_season>: Specify the last season to scrape (e.g., 2023).
    -w <num_workers>: Number of workers for parallel processing (e.g., 4).

Example:

bash

    cd box_score
    chmod +x run_box_scores.sh
    ./run_box_scores.sh -s 2023 -e 2023 -w 4

    This will scrape all game data from the 2023 season (2023-2024).

PrizePicks Projections

To scrape PrizePicks projections, run the following command in the home directory:

bash

python3 prizepicks_scrape.py

This documentation provides all necessary steps for installation and data scraping in the Prize Harvest project. Happy coding!
