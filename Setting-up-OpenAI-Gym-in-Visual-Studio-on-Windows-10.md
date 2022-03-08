In this tutorial, I will cover the steps necessary to set up an OpenAI Gym environment and cartpole balancing simulation in Visual Studio on Windows 10.

## Python Install
Stated in the [OpenAI documentation](https://gym.openai.com/docs/), you must have a python version greater than 3.5 installed.

You can check your python version by opening your Command Prompt and typing 
```
python --version
```
If you get the message

> Python was not found; run without arguments to install from the Microsoft Store

Then you either don't have Python installed or you're missing the necessary environment variables.

If you certain python is installed and are missing the necessary environment variables they can be resolved in the installation process.

You can install python one of three ways

1. From Microsoft Store [Python 3.10](https://www.microsoft.com/store/productId/9PJPW5LDXLZ5)
2. Visual Studio Installer
   - Click "Modify" on your prefered Visual Studio Version
   - Check "Python Development"
   - Then click "Modify" at the bottom right of the screen.
3. Direct from [python.org/downloads](https://www.python.org/downloads/)

I recommend the first method using Microsoft Store.

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/python-msstore.PNG?raw=true)

## Visual Studio Install

Next lets setup our Visual Studio Environment.

Install Visual Studio by downloading [Visual Studio Community](https://visualstudio.microsoft.com/downloads/) which will also install Visual Studio Installer.

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/vs-installer.PNG?raw=true)

Once you install your prefered version of Visual Studio click on the "Modify" button to get "Python Development" addons. You don't need to add any other versions of Python since it's already installed. 

I don't recommend installing Python through Visual Studio because the environment varaibles will need to manually be resolved. 

![vs-options](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/vs-packages.PNG?raw=true)

## Install OpenAI packages in Visual Studio

Once installed open Visual Studio and create a new "Python Application" project.

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/new-project.PNG?raw=true)
 
In your new project make sure Python is set to the right version. (3.1 in our case)

Then click on the green "Packages" button to install OpenAI Gym.

Once the package manager opens search "gym" and you will see the following option:

- Run command: pip install gym

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/install-gym.PNG?raw=true)

You can verify gym was installed through your console window. Repeat the previous step if you have any other missing packages which usually pop up as import errors when you try to run code later on. 

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/console-gym.PNG?raw=true)

You will also need to install package "pygame".

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/pygame.PNG?raw=true)

Now let's add some CartPole example code from the [docs](https://gym.openai.com/docs/).  

```py
import gym
env = gym.make('CartPole-v0')
env.reset()
for _ in range(1000):
    env.render()
    env.step(env.action_space.sample()) # take a random action
env.close()
```

After you add your code snippet go ahead and run the python script with the "Start" button.

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/cartpole-code.PNG?raw=true)

Success! You should see a cartpole window appear along with a console window in the background. 

![](https://github.com/sushillouis/GameAI/blob/main/img/tutorials/cartpole.PNG?raw=true)