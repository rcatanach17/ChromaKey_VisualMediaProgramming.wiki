Welcome to the ChromaKey_VisualMediaProgramming wiki!

## Initial testing of chroma-key algorithm:
<br />
Initial video:
![2022-11-30 (2)](https://user-images.githubusercontent.com/118682705/204851255-ef9dd5ce-3392-4ef3-a92a-e18020a6d7e2.png)

Background that will replace green screen:
![](https://th.bing.com/th/id/R.1851c208b5fbab690f634d80725c5be2?rik=6pmCwYdByCcejA&pid=ImgRaw&r=0)
<br />
Result:
![chroma](https://user-images.githubusercontent.com/118682705/204851978-0975a7ff-c387-49ec-9392-d50a09cf6171.png)

<br />
Results showed  that the green screen we used blended in with the foreground too much. This led to the thought that the shade of green might not be the best for it is to light and thus easier to blend in with the foreground. New video will be filmed with a more deep green color and settle lighting.
<br />

## Final output
To improve the result of our chroma-keying, we also made some modification in our code and in our techniques. 

Firstly, thanks to the new video that we took, we made a better mask for the green screen. This mask was built after we found the hue value for the green screen.
After that, the mask was not ready to use yet. So we looked to find a method that can improve it. We found very good technique named dilation. 

<br />
Final output with changed background:
![2022-11-30 (1)](https://user-images.githubusercontent.com/118682705/204852100-44694e89-5fa7-442d-9f5c-1187f48a4523.png)

