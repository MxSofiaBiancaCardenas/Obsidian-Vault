https://stackoverflow.com/questions/54969332/docker-ros-automatic-start-of-launch-file

apt update and the likes are for people
apt-get update are for scripts such as dockerfile

if running on linux
```
# Give Docker permission to access X server
xhost +local:docker

# Then run again
docker run -d -it --rm \
  --name turtle_container \
  --network host \
  --privileged \
  -e DISPLAY=$DISPLAY \
  -e QT_X11_NO_MITSHM=1 \
  -e ROS_DOMAIN_ID=0 \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  turtle_project
```

Dockerfile for turtle project
```
FROM osrf/ros:jazzy-desktop

RUN apt-get update && apt-get install -y\
	ros-jazzy-turtlesim \
	python3-pip \
	python3-colcon-common-extensions \
	&& rm -rf /var/lib/apt/lists/*

RUN mkdir -p /ros2_ws/src

WORKDIR /ros2_ws

COPY ./robot_interfaces /ros2_ws/src/robot_interfaces/
COPY ./turtle_project /ros2_ws/src/turtle_project/
COPY ./robot_bringup /ros2_ws/src/robot_bringup/

RUN /bin/bash -c "source /opt/ros/jazzy/setup.bash && \
	colcon build --symlink-install"

RUN echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc && \
	echo "source /ros2_ws/install/setup.bash" >> ~/.bashrc

CMD ["/bin/bash", "-c", "source /opt/ros/jazzy/setup.bash && source /ros2_ws/install/setup.bash && ros2 launch robot_bringup turtle_project.launch.xml"]
```


building an image
```
docker build -t turtle_project .
```

build and run the container
```
docker run -it --rm   --name turtle_container   --network host   --privileged   -e DISPLAY=:0   -e QT_X11_NO_MITSHM=1   -e ROS_DOMAIN_ID=0   -v /tmp/.X11-unix:/tmp/.X11-unix:rw   turtle_project
```



# YOLO
```
FROM ros:jazzy AS robot_interfaces

WORKDIR /ros2_ws

RUN mkdir -p src/robot_interfaces
RUN mkdir -p src/my_yolo_pkg

COPY ./src/robot_interfaces ./src/robot_interfaces
COPY ./src/my_yolo_pkg ./src/my_yolo_pkg

RUN apt-get update && apt-get install -y \
    libpq-dev \
    gcc \
    python3-pip \
    python3-colcon-common-extensions \
    libgl1 \
    libgtk2.0-dev \
    pkg-config

# Download depthai dependencies
RUN wget -qO- https://docs.luxonis.com/install_dependencies.sh | bash

RUN rosdep init || true

RUN rosdep update && \
    rosdep install --from-paths src --ignore-src -r -y 

RUN pip3 install -r ./src/my_yolo_pkg/requirements.txt --break-system-packages && \
    pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu128 --break-system-packages

# Build the workspace
RUN /bin/bash -c "source /opt/ros/jazzy/setup.bash && colcon build"

CMD ["/bin/bash", "-c", "source /opt/ros/jazzy/setup.bash && source /ros2_ws/install/setup.bash && ros2 run my_yolo_pkg object_detection --ros-args -p od_model:='/ros2_ws/model_5_rtdetr'"]
```

RUNTIME
```
docker run --rm \
    --gpus all \
    --privileged \
    -v /dev/bus/usb:/dev/bus/usb \
    --device-cgroup-rule='c 189:* rmw' \
    -e QT_QPA_PLATFORM=xcb \
    -e DISPLAY=$DISPLAY \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v ./model_5_rtdetr:/ros2_ws/model_5_rtdetr \
    --name yolo-package-container \
    --network host \
    yolo-package-image
```


# Database Connection
```
FROM postgres:18

RUN apt-get update && apt-get install -y python3 python3-pip && \    
rm -rf /var/lib/apt/lists/*

WORKDIR /mailroom_dbCOPY mock_db.py .
RUN pip3 install psycopg2-binary --break-system-packages

ENV POSTGRES_USER=mailroom
ENV POSTGRES_PASSWORD=pearlywhite2023
ENV POSTGRES_DB=mailroom_db
EXPOSE 5432
```
```
docker build -t mailroom_db:1 .
```
```
docker run --rm -it --name postgres_container \
	-p 5431:5432 \
	-v mailroom_data:/var/lib/postgresql \
	mailroom_db:1
```

# OLD_OCR
build
```
dev_ws/src$ docker build -f old_ocr/Dockerfile -t old_ocr .
```

need to change the requirements.txt
```
# Error
The user requested tokenizers == 0.21.4
paddlex[ie,multimodal,ocr] 3.0.0 depends on tokenizers == 0.19.1; extra == "ie"
```

```
FROM robot_interfaces:1

  

RUN apt-get update && apt-get install -y\

python3-pip \

python3-colcon-common-extensions \

&& rm -rf /var/lib/apt/lists/*

  

WORKDIR /ros2_ws

  

COPY ./src/old_ocr ./src/old_ocr/

  

RUN pip3 install -r ./src/old_ocr/requirements.txt --break-system-packages \

&& rm -rf /root/.cache/pip

  

RUN rosdep init || true

  

RUN rosdep update && \

rosdep install --from-paths src --ignore-src -r -y

  

RUN /bin/bash -c "source /opt/ros/jazzy/setup.bash && \

colcon build"

  

CMD ["/bin/bash", "-c", \

"source /opt/ros/jazzy/setup.bash && \

source /ros2_ws/install/setup.bash && \

ros2 run new_od_ocr ocr_server"]
```


to activate `ros_env`
```
source /home/mailroom/dev_ws/ros_env/bin/activate
```
## Tasks
1. Dockerize old_ocr package with `FROM robot_interfaces:1`
2. change db credentials in db_utils
```
local_conn = psycopg2.connect(
            host="127.0.0.1",  
            database="local_db",
            user="postgres",
            password="pearlywhite2023"
        )
```
3. Find a way to initialize data with the database
    1. Make a function to check if there is data
        1. If there is no data, insert the data from the given CSV files
    2. Make sure there is a volume to save the data `mailroom_db:/var/lib/postgresql`


```
def check_result(self):
	cur.execute("""SELECT * FROM registered_names""")
	result = cur.fetchall()
	return result
```

```
import csv

result = self.sync_db.check_result() (function that checks presence of data)
if not result:
	data_folder = 'data'


```

```
result = self.sync_db.check_result()
if not result:
    data_folder = 'data'
    
    try:
        csv_files = [f for f in os.listdir(data_folder) if f.endswith('.csv')]
        
        for csv_file in csv_files:
            csv_path = os.path.join(data_folder, csv_file)
            
            with open(csv_path, 'r', encoding='utf-8') as file:
                csv_reader = csv.DictReader(file)
                data = list(csv_reader)
                self.sync_db.insert_data(self.local_cursor, self.local_conn, data)
                print(f"Inserted {len(data)} records from {csv_file}")
                
    except FileNotFoundError:
        print("Data folder not found")
    except Exception as e:
        print(f"Error inserting CSV data: {e}")

# Continue with the rest of your initialization
```

```
result = self.sync_db.check_result()
if not result:  # Only runs if database is empty
    data_folder = 'data'
    
    try:
        csv_files = [f for f in os.listdir(data_folder) if f.endswith('.csv')]
        
        for csv_file in csv_files:
            csv_path = os.path.join(data_folder, csv_file)
            table_name = csv_file.replace('.csv', '')
            
            with open(csv_path, 'r', encoding='utf-8') as file:
                csv_reader = csv.reader(file)
                headers = next(csv_reader)
                format_string = ",".join(["%s"] * len(headers))
                
                for row in csv_reader:
                    self.local_cursor.execute(
                        f"""
                        INSERT INTO {table_name} ({",".join(headers)})
                        VALUES ({format_string})
                        """,
                        row
                    )
                
                self.local_conn.commit()
                print(f"Inserted data from {csv_file} into {table_name} table")
                
    except Exception as e:
        self.local_conn.rollback()
        print(f"Error inserting CSV data: {e}")
```



last update
```
FROM robot_interfaces:1 AS builder

RUN apt-get update && apt-get install -y\

python3-pip \

python3-colcon-common-extensions \

&& rm -rf /var/lib/apt/lists/*

  

WORKDIR /ros2_ws

  

COPY ./src/old_ocr/requirements.txt /tmp/requirements.txt

RUN pip3 install \

--break-system-packages \

--prefer-binary \

--ignore-installed PyYAML \

-r /tmp/requirements.txt

  

RUN rosdep init || true

RUN rosdep update

  

COPY ./src/old_ocr ./src/old_ocr/

RUN rosdep install --from-paths src --ignore-src -r -y

  

RUN /bin/bash -c "source /opt/ros/jazzy/setup.bash && \

colcon build"

  

CMD ["/bin/bash", "-c", \

"source /opt/ros/jazzy/setup.bash && \

source /ros2_ws/install/setup.bash && \

ros2 run new_od_ocr ocr_server"]
```

```
FROM robot_interfaces:1

  

RUN apt-get update && apt-get install -y\

python3-pip \

python3-colcon-common-extensions \

&& rm -rf /var/lib/apt/lists/*

  

WORKDIR /ros2_ws

  

COPY ./src/old_ocr/requirements.txt /tmp/requirements.txt

RUN --mount=type=cache,target=/root/.cache/pip \

pip3 install \

--break-system-packages \

--prefer-binary \

--ignore-installed PyYAML \

-r /tmp/requirements.txt

  

RUN rosdep init || true

RUN rosdep update

  

COPY ./src/old_ocr ./src/old_ocr/

RUN rosdep install --from-paths src --ignore-src -r -y

  

RUN /bin/bash -c "source /opt/ros/jazzy/setup.bash && \

colcon build"

  

CMD ["/bin/bash", "-c", \

"source /opt/ros/jazzy/setup.bash && \

source /ros2_ws/install/setup.bash && \

ros2 run new_od_ocr ocr_server"]
```

```
 docker run --rm --name ocr_container dev_ws-old_ocr:latest
/usr/local/lib/python3.12/dist-packages/paddle/utils/cpp_extension/extension_utils.py:718: UserWarning: No ccache found. Please be aware that recompiling all source files may be required. You can download and install ccache from: https://github.com/ccache/ccache/blob/master/doc/INSTALL.md
  warnings.warn(warning_message)
Serial connection failed: [Errno 2] could not open port /dev/Turntable: [Errno 2] No such file or directory: '/dev/Turntable'
Traceback (most recent call last):
  File "/ros2_ws/install/new_od_ocr/lib/new_od_ocr/ocr_server", line 33, in <module>
    sys.exit(load_entry_point('new_od_ocr==0.0.0', 'console_scripts', 'ocr_server')())
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/ros2_ws/install/new_od_ocr/lib/python3.12/site-packages/new_od_ocr/ocr_server.py", line 505, in main
    node = OldOCRServerNode()
           ^^^^^^^^^^^^^^^^^^
  File "/ros2_ws/install/new_od_ocr/lib/python3.12/site-packages/new_od_ocr/ocr_server.py", line 59, in __init__
    local_db = self.sync_db.connect_to_db()
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/ros2_ws/install/new_od_ocr/lib/python3.12/site-packages/new_od_ocr/submodule/db_utils.py", line 8, in connect_to_db
    local_conn = psycopg2.connect(
                 ^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/dist-packages/psycopg2/__init__.py", line 122, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
psycopg2.OperationalError: connection to server at "localhost" (::1), port 5431 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?
connection to server at "localhost" (127.0.0.1), port 5431 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?
```