Install this repository:
git clone https://github.com/TCNJSwEngg/S20-T11.git

IF YOU DO NOT USE GIT CLONE, THE ENTIRE GIT SYSTEM WILL BREAK! USE CLONE!

Once cloned, navigate to the S20-T11/src/ directory and install the project dependencies.

bundle install rails db:migrate

In order to populate the DB with the Municipality Social Data, do the following:

Run the rails server with rails server --binding YOUR_IP_ADDR
Navigate to hostname:3000/municipality_social_data
Select Import CSV button and upload the appropriate CSV file.