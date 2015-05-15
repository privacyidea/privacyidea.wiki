We need to have a REST API / endpoint to create new CA connectors, modify them and delete them.

This will manage the database table caconnector with the class CAConnector.

The function *save_caconnector*, *delete_caconnector*... in the module lib/caconnector.py are used for this.

REST API
========

GET /caconnector/[name]
-----------------------

   returns the list of all CA connectors or a specific CA connector

POST /caconnector/[name]
------------------------

   create a new or update a CA connector

DEL /caconnector/[name]
-----------------------

   Delete a CA connector


