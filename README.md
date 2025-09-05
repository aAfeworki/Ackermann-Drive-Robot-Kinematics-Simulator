# Ackermann-Drive-Robot-Kinematics-Simulator
Interactive Forward and Inverse Kinematics simulators for an Ackermann drive robot. Includes a slider-controlled forward kinematics simulator and a mouse-click driven inverse kinematics simulator, built in Python with Matplotlib for robotics research and education.



This repository provides forward and Inverse Kinematics simulators for an Ackermann drive robot.  
It demonstrates car-like motion where the front wheels steer, making it highly relevant for autonomous vehicles and mobile robotics.

The project includes two interactive modes:

- Forward Kinematics Simulator
  Control the steering angle and velocity using sliders, and visualize the resulting trajectory of the robot.  

![image alt](https://github.com/aAfeworki/Ackermann-Drive-Robot-Kinematics-Simulator/blob/main/Forward_Kinematics_Simulator_for_Ackermann_Drive.png?raw=true)

- Inverse Kinematics Simulator
  Click anywhere in the workspace to set a target position, and the robot computes the required steering and velocity commands to reach the goal.  

![image alt](https://github.com/aAfeworki/Ackermann-Drive-Robot-Kinematics-Simulator/blob/main/Inverse_Kinematics_for_Ackermann_Drive.png?raw=true)


✨ Features

      - 📌 Forward Kinematics with slider controls  
      - 📌 Inverse Kinematics with mouse-click target input  
      - 📌 Real-time trajectory visualization using Matplotlib  
      - 📌 Educational tool for teaching car-like steering models  
      - 📌 Extensible for autonomous driving research  





Requirements:
    Python 3.12


    NumPy


    Matplotlib


    Tkinter (bundled with most Python installations)



🚀 Usage

    Forward Kinematics Simulator
Run:
python forward_kinematics.py

Adjust sliders for velocity and steering angle.


Observe how the Ackermann steering geometry affects the robot’s motion.


    Inverse Kinematics Simulator
Run:
python inverse_kinematics.py

Click a target point on the workspace.


The robot calculates required control inputs and attempts to drive toward the target.





📚 Background

  Ackermann drive robots replicate the kinematics of real cars, where only the front wheels steer.
  Forward kinematics determines the trajectory based on the steering angle and velocity.
  Inverse kinematics computes the necessary steering and velocity to reach a given target point.
  These simulators are designed to give students and researchers an intuitive grasp of Ackermann steering geometry.

🤝 
  Contributions are welcome!
  Open issues for bug reports or feature requests


Submit pull requests for improvements



📜 License
This project is licensed under the MIT License.

👨‍💻 Author
    Developed by Afework Alemu ✨
    If you find this project useful, please consider giving it a ⭐ on GitHub!
