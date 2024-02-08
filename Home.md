# HASKI Setup Help

This Wiki should help you to set up the HASKI System in total with the Repository. It will cover the different steps you have to undertake to run the system.

***
# Setup Steps
* Start the Traefik container in the `traefik` folder with `docker compose up -d`
* Generate the keys for the Backend (follow the instructions [here](https://github.com/HASKI-RAK/HASKI-Backend#setup)) in the `backend/keys` folder
* Start the Moodle Container in the Moodle folder with `docker compose up -d`
* Log in to the Moodle System (Inital User Name: user, initial password: bitnami)
* Go to `Site Administration -> Plugins -> Manage Tools` to set up the LTI Tool
* Click on `Configure a tool manually` 

![grafik](https://github.com/HASKI-RAK/setup/assets/49634213/a2d2d442-5849-423d-9d3e-1cdced0bf6b4)

* Set the tool settings according to your setup and the picture below (URLs including https://)

![grafik](https://github.com/HASKI-RAK/setup/assets/49634213/634718ca-50ae-4d87-bdda-5427d254c231)

* Save the changes
* Open the burger icon in the overview page to get the data for the Backend setup

![grafik](https://github.com/HASKI-RAK/setup/assets/49634213/31ec6181-3e29-4399-bc93-b332df1d0d54)

* You need the `Client ID` and data from the `Public keyset URL`

![grafik](https://github.com/HASKI-RAK/setup/assets/49634213/63fe7f0b-d9f8-48cc-a399-957aada47fd3)

* Create a course in the Moodle System
* Add an external tool, where you select the HASKI LTI with the following settings:

![grafik](https://github.com/HASKI-RAK/setup/assets/49634213/ed942359-1865-4470-9d45-32eaf543b6ad)

* To allow the Moodle to be used as an iFrame, go to `Site Administration -> General -> Security -> HTTP Security` and allow frame embedding here

![grafik](https://github.com/HASKI-RAK/setup/assets/49634213/f21e4af4-de01-49a8-904b-3d5c9b068ace)

* Next, start the HASKI Database Container in the `database` folder with `docker compose up -d`
* Get the IP Address of the postgres container with `docker inspect <id> | grep IPAddress` for the Backend setup
* Adjust the `.flaskenv` file in the backend folder to your needs. The `CLIENT_ID` (Client ID), `KEY_ID` (Public keyset URL -> kid)  and `KEY_N_VALUE` (Public keyset URL -> n) are taken from the Moodle LTI Setup.
* Start the Backend container with `docker compose up -d`
* Start the LRS container in the `learning_analytics` folder with `docker compose up -d`
* Log in to your LRS and navigate to `Credentials Management` to create your API Key. Press `Add new Credentials`
* Take the public and the secret key and encode them as Base64 in the format `<public_key>:<secret_key>`
* Navigate to the `frontend/config` folder and adjust the `env.production.json` file to your needs. Add the LRS base64-encoded key here with the prefix `Basic `
* Next, start the Frontend Container in the `frontend` folder with `docker compose up -d`
* Navigate back to your Moodle System online and install the [HASKI Minimal Theme Plug-In](https://github.com/HASKI-RAK/theme_haskiminimal) in your installation
* Select the HASKI Minimal Design as default design
* Install the Moodle xAPI-Plug-In in your installation
* Setup the Plugin with the following data:

![grafik](https://github.com/HASKI-RAK/setup/assets/49634213/581b8b04-ca1e-4ce1-a8dd-141ccb335e2d)

* If you do not want to send the data in batches, remove the checkbox at `Send statements by scheduled task?`
* Check all boxes in the `Filter logs` section
* Save the changes
* Enable the xAPI-Plug-In

***
# Fill the HASKI System with data
* Create users within the Moodle system
* Add all needed users to the course
* Create topic-sections for your course
* Upload all learning elements to the course
* Add the data to the HASKI DB

***
# FAQ
_**How can I find the IDs in Moodle?**_

To find the IDs in Moodle, hover over the user/the course/ the learning element to see the link preview. Within the link, you typically find something like "id=xyz", where xyz is a number and the needed lms_id.



_**What tables do I need to fill in the HASKI DB and in which order?**_

In order to run a minimum filled HASKI System, follow these steps and fill the tables in this order:
* _haski_user_
* _teacher_/_course_creator_/_student_/_admin_
* _settings_
* _course_
* _course_creator_course_
* _topic_
* _course_topic_
* _learning_element_
* _topic_learning_element_
* _learning_characteristics_
* _learning_style_
* _knowledge_
* _learning_analytics_
* _learning_strategy_
* _student_course_
* _student_topic_
* _learning_path_ (if needed for e.g. standard learning paths or questionnaire topics, otherwise no need to fill)
* _learning_path_learning_element_ (if needed for e.g. standard learning paths or questionnaire topics, otherwise no need to fill)

All other tables are optional and don't need to be filled to run HASKI. They will be filled out by the system during run time.