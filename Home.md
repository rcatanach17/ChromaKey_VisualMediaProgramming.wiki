Welcome to the ChromaKey_VisualMediaProgramming wiki!

## Initial testing of chroma-key algorithm:
<br />
Initial video:
![2022-11-30 (2)](https://user-images.githubusercontent.com/118682705/204849366-ecd41705-c14f-42f1-9f64-29f523603c58.png)
<br />
Background that will replace green screen:
![Image.jpeg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/003f016a-7ebb-4756-94e8-f3001d6a8947/Image.jpeg)
<br />
Result:
![Image (1).jpeg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1eae6a16-5ab8-4ce2-a1f3-2b629d940fee/Image_(1).jpeg)
<br />
Results showed  that the green screen we used blended in with the foreground too much. This led to the thought that the shade of green might not be the best for it is to light and thus easier to blend in with the foreground. New video will be filmed with a more deep green color and settle lighting.
<br />

## Final output
To improve the result of our chroma-keying, we also made some modification in our code and in our techniques. 

Firstly, thanks to the new video that we took, we made a better mask for the green screen. This mask was built after we found the hue value for the green screen.
After that, the mask was not ready to use yet. So we looked to find a method that can improve it. We found very good technique named dilation. 

<br />
Final output with changed background:
![2022-11-30 (1)](https://user-images.githubusercontent.com/118682705/204850749-b2bb31a7-0e7e-43d0-b80f-d019da39437a.png)
