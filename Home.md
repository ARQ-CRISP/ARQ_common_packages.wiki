# How to create a Gazebo world without using the GUI

As explained [here](https://github.com/ARQ-CRISP/ARQ_common_packages), you can create Gazebo worlds with a GUI by following this [link](https://shadow-experimental.readthedocs.io/en/latest/user_guide/1_6_software_description.html#creating-a-new-world-scene). Now let's see how to create a Gazebo world without installing other repositories. </br>
The **most** important part is having all the objects you want to add to your world to be in the folder that you have specified for **GAZEBO_MODEL_PATH** and **GAZEBO_WORKSPACE_PATH**. Once this is done, you can just edit the following template:
```xml
<?xml version="1.0" ?>
<!-- Must be a sdf file -->
<sdf version="1.5">
    <world name="default">
        <!-- Add a source of light, which is very important if embedding a camera -->
        <light name='sun' type='directional'>
            <cast_shadows>1</cast_shadows>
            <pose frame=''>0 0 10 0 -0 0</pose>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.1 0.1 0.1 1</specular>
            <attenuation>
                <range>1000</range>
                <constant>0.9</constant>
                <linear>0.01</linear>
                <quadratic>0.001</quadratic>
            </attenuation>
            <direction>-0.5 0.5 -1</direction>
        </light>
        <!-- Include one after the other the different objects you want to add -->
        <include>
            <!-- the "model://" refers to the GAZEBO_MODEL_PATH and "my_first_model" refers to the name of the folder containing, the sdf and config file-->
            <uri>model://my_first_model</uri>
            <!-- Whether you want to make the object static (meaning that it will ignore all applied forces) -->
            <static>true</static>
            <!-- Name you want to give to the model -->
            <name>my_first_model</name>
            <!-- Create the reference frame that is going to be used by the pose provided in the model file -->
            <pose>0.0 0.0 0.0 0 0 0</pose>
        </include>
        <!-- model2 -->
        <include>
            <uri>model://my_second_model</uri>
            <static>true</static>
            <name>my_second_model</name>
            <pose>0.0 0.0 0.0 0 0 0</pose>
        </include>
        <!-- Physics parameters -->
        <physics type="ode">
            <gravity>0.000000 0.000000 -9.810000</gravity>
            <ode>
                <solver>
                    <type>quick</type>
                    <iters>100</iters>
                    <precon_iters>0</precon_iters>
                    <sor>1.000000</sor>
                </solver>
                <constraints>
                    <cfm>0.000000</cfm>
                    <erp>0.500000</erp>
                    <contact_max_correcting_vel>1000.000000</contact_max_correcting_vel>
                    <contact_surface_layer>0.00000</contact_surface_layer>
                </constraints>
            </ode>
            <real_time_update_rate>0.000000</real_time_update_rate>
            <max_step_size>0.001000</max_step_size>
        </physics>
        <scene>
            <ambient>0.4 0.4 0.4 1</ambient>
            <background>0.7 0.7 1 1</background>
            <shadows>1</shadows>
        </scene>
        <!-- Display configuration -->
        <gui fullscreen='0'>
            <camera name='user_camera'>
                <pose frame=''>2.8784 4.2586 1.43117 0 0.083643 -2.30699</pose>
                <view_controller>orbit</view_controller>
            </camera>
        </gui>
    </world>
</sdf>
```
Once modified, you can save the file with a *.world* extension, and that's it you have your Gazebo world created!