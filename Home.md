### Before continuing 

For some reason, `PiCamera2` does not want to work in the virtual environment, so it might be necessary to use global (system) python3 interpreter. So, if you want to use `PiCamera2` package for the project, do not follow the `uv` guidelines.

---

### Main idea

This project hosts the codebase that handles the core processing for the smart lock capabilities. 

The core features are:

- face recognition, the main handler is located in `core/face_recognition.py`
- action for lock, the main handler is located in `core/security.py`
- database interactions, the main handlers are located in `database/` directory
- MQTT broker connection, the main handler is located in `mqtt/mqtt.py`
- MQTT incoming message, the main handler is located in `mqtt/message_handler.py`

### Install instructions

1. [Install Docker and start Database](Install-Docker-and-create-DB-container)
2. [Initialize Database](Initialize-Database-(Cassandra-or-ScyllaDB))
3. [Install Cmake](Install-Cmake)
4. [Install python packages](Required-packages-(manual-install))
5. [Using `uv` package manager](Using-`UV`-package-manager) (Optional, but highly recommended, unless you use `PiCamera2`) 