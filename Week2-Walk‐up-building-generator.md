[p5.js project link](https://editor.p5js.org/wyk090877/full/wQt0dBGZQ)

This building generator is a project that explores how chance and control can be managed. First of all, the number of stories (HeightY), number of windows (windowX), width and height of the stories, width of the windows, and curvature of the window corners of each building are randomly determined, which is a device to introduce unpredictability in the building generation process. The height and number of windows make the structure of each building varied, allowing the same code to generate different shapes of buildings every time. These randomly generated values change the character and appearance of the buildings, providing visual variety to the user. 

However, there are also elements included to control this randomness. To prevent the randomness from causing buildings to go outside of the Kenverse or windows to stick out of the building if not controlled, we adjusted the random values to be within an appropriate range and made sure that the default position of the building, the height of the windows, and the decoration of the floors follow set proportions, while the spacing between windows and the basic shape of the building remains constant. This introduces randomness while also ensuring visual consistency. In this way, we were able to strike a balance between control and unpredictability, creating a variety of outcomes while keeping the form in line with the program's objectives. 

![results](https://github.com/user-attachments/assets/8e43b87d-8a8f-47ce-b73c-820948c317c0)

When creating this building generator, the most important thing was that the same shape should be generated over and over again and that the position should be moved by the value specified in the variable at the time of creation. While researching related features, I found the following post that explains the use of for loops and nested loops: [for loop link](https://happycoding.io/tutorials/p5js/for-loops)

I used a for loop to make the floors of the building repeat as many times as the result of the heightY variable so that they are drawn on the canvas. I also used another for loop inside the for loop to make the windows repeat as many times as the windowX variable so that they can repeat vertically as many times as the heightY variable. 

Here are the initial sketches of the project
![IMG_5804](https://github.com/user-attachments/assets/8f10f893-b5c1-4db9-8d1b-5e320fb8fbbb)
![IMG_5805](https://github.com/user-attachments/assets/7767287f-e1c4-48f2-ae6e-97fb14a27f6c)