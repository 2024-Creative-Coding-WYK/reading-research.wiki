Reading response

10 PRINT CHR$(205.5+RND(1)); : GOTO 10 deals with randomness in computing. The main part of the article I read was that the author used a pseudorandom algorithm to generate values that look like real randomness using deterministic rules. The author also discussed randomness in an artistic context, citing artists such as Marcel Duchamp and John Cage as examples of using randomness to break the mold of traditional aesthetics and rationality. In conclusion, the author said that randomness in computing and art is not just for random results but for structured randomness. 

Reading this article reminded me of Kate Compton's article from last week. Generators are based on randomness, but to give users value to the results of the generator, it is necessary to give them appropriate control and balance to provide a meaningful experience. Reading the two articles over the past two weeks, I felt that randomness should be used to achieve unexpected results rather than something random.

****Random Number Generator

![IMG_6437](https://github.com/user-attachments/assets/feca3d34-bc67-4738-ad95-9e753182b818)

My random number generator is divided into 3 main parts 

![IMG_6437 2](https://github.com/user-attachments/assets/a6d44e66-2c92-4f49-8411-37a6bd5087f3)

1. the initial part consists of a hose and a slope for the 3 marbles to roll on. When the marble is first dropped, it bounces back and forth between the three misaligned hills and falls into the funnel. The funnel is connected to a hose, and the end of the hose has three prongs.
> - The three slopes are not in a straight line, but instead are out of alignment, emphasizing the Rube Goldberg style of inefficiency.

![IMG_6437 3](https://github.com/user-attachments/assets/fd6a553d-63ff-475a-825b-01a9f1b6cf0c)

2. Each prong is connected to one of three outdoor Plinko boards. The bottom of the board is divided into spaces that represent angles or numbers, and these values are randomly assigned. When a marble lands on the bottom of a Plinko board, a laser reader recognizes the marble's position and sends the information to the arrow launcher. The value of the first Plinko determines the x-angle of the launcher, the second the y-angle, and the last the power of the shot. 
> - The Plinko board is randomized by the way it generates the results, but we added more randomization by recognizing the values with a laser reader. Since it is outdoors, if something sits in front of the reader, it will be different from the actual value of the Plinko board. 

![IMG_6437 4](https://github.com/user-attachments/assets/e8b30b05-fb76-4254-8442-33becc5ff76a)

3. The arrow launcher, which is installed outdoors, fires the bow at the numbered targets according to the resulting values and marks the number of the section of the target where the arrow hit. If the arrow goes off the target, it is labeled as 0. 
> - The bow is affected by the wind, which adds to the unpredictability.  