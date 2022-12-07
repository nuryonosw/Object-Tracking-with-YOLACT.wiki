Welcome to the Object-Tracking-with-YOLACT wiki!

**It works on docker**

 
`xhost +local:docker`


`docker run -it --privileged --net=host --gpus all     --env="NVIDIA_DRIVER_CAPABILITIES=all"     --env="DISPLAY"     --env="QT_X11_NO_MITSHM=1"     --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" yolactros_nvidia_cudnn_melodic_conda`

`roscore`

`cd ~/tracking_ws`

`source devel/setup.bash`

`conda activate yolact`

`rosrun yolact_ROS eval_ROS.py --trained_model=src/yolact_ROS/src/weights/yolact_resnet50_54_800000.pth --score_threshold=0.5 --top_k=15 --image=depth`


`pip install -U labelme`