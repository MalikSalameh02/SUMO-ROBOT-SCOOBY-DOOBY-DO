# SUMO Robot 2023
This project is focused on designing, building, and programming autonomous sumo robot for the competitive world of Sumo Robotics. This sumo robot combines elements of engineering, robotics, and artificial intelligence to create powerful sumo robot capable of battling opponents in the Sumo ring.

![image](https://github.com/limahamad/SUMO2023/assets/88988140/fea8560b-c86f-4407-9517-0a9e3a82ad04)


Key Features:
1. Robust Mechanical Design.
2. Intelligent Sensor Integration.
3. Powerful Actuators.
4. AI and Machine Learning.



Join us on this exciting journey as we push the boundaries of robotics and artificial intelligence in the world of Sumo Robotics.This project offers a thrilling opportunity to delve into the world of autonomous robots. Let's create a Sumo that dominates the ring!

//Software 
Prerequisites:

Python (Virtual Environment) - Version 3.9.13
CUDA - Version 11.2
PyTorch - Version 2.0.1+cu118
unity - 2021
mlagents - version 1.0.8
Note: Please ensure that you have these prerequisites installed before proceeding with the project setup.


![Screenshot 2023-05-09 232904](https://github.com/limahamad/SUMO2023/assets/88988140/f5162001-5f6f-458f-bbc2-5e1f275e3527)


Data Collection and Labeling:

![roboflowSumo](https://github.com/limahamad/SUMO2023/assets/88988140/25410ef8-cfe8-4d9d-b173-39cb11b35def)

The dataset used for training consisted of more the 2k pictures collected from multiple sources and was manually labeled using Roboflow, a popular tool for data annotation and management.
You can find the labeled dataset at the following Roboflow link: https://app.roboflow.com/just-knpj1/2023-otmc1/3


Training:



The YOLOv8 model was used for training the Sumo.
The repository for training YOLOv8 can be found at: https://colab.research.google.com/drive/1aE4f8ClewPzLjwffYJvBN6yPZzmcAEal#scrollTo=5L29HzHwATSB



Simulated environment :


![Screenshot 2023-06-30 203446](https://github.com/limahamad/SUMO2023/assets/88988140/a07f3bdd-6ca6-4486-b5eb-f6dafff9db6a)

The Unity game engine provides a powerful platform for creating virtual environments and simulations. In this project, Unity environment was utilized to create a simulated Sumo environment for training the sumo robot using a combination of Unity's built-in physics engine, custom scripts. 


Unity with ML-Agents 
Unity supports using ML-Agents (Machine Learning Agents) packages. ML-Agents provide a framework for training intelligent agents using various machine learning algorithms, such as reinforcement learning(RL).

Inference:
After training the model , we performed inference using the ONNX model generated from ML-Agents.

//Hardware
ESP: 
ESP microcontroller board was utilized for controlling the sumo's hardware and interface with the sensors and control the robot's motion.





