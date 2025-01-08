

### Install `uv` package manager

[Link to the GitHub repository](https://github.com/astral-sh/uv)

---

**Warning**:

*Before proceeding with this section, please check instructions below on how to install `uv` package manager.
The instructions are included at the bottom of the page.*
*If you do not want to use `uv` that's OK, but please make sure to install all necessary packages.*

---

1. Set up a virtual environment:

```
uv venv --python 3.11.9
```

2. Install the required dependencies (current file is not up-to-date):

```
uv sync
```

3. Manual `uv` install

```
uv install loguru cassandra-driver pillow numpy paho-mqtt
```

Here, in order to actually install this library, you will first need to install `Cmake` and `build-essential` like tools, so `gcc` in general.

```
uv install face-recognition
```

*Note: Even though it rarely happens on some systems, `setuptools` were not installed causing the `face-recognition` library to fail to access the API*

Here, I give it separately because it will take a moment to install.

```
uv install opencv-python
```

**!Please make sure that you are installing the packages in the correct python environment!**

*Note: `dlib` requires CMake.*

---

**Note**

For some reason, `PiCamera2` does not want to work in the virtual environment, so it might be necessary to use global (system) python3 interpreter. So, if you want to use PiCamera2` package for the project, do not follow the `uv` guidelines.