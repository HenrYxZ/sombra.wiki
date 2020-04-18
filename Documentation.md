## The 10 steps to generate the image
1. `setup_scene` sets up lights, objects and cameras into a scene
2. `render` function uses the given scene and height and width
3. iterates over the screen pixels and using the camera gets xp and yp positions in that window in world coordinates
    1. creates a ray that goes from the camera to that (xp, yp) position
4. `raytrace` function is called using the ray and the scene
    1. iterate on the objects and find the closest intersection and
    2. `compute_color` for the point of the ray in the object with the closest intersection
5. to do that it gets the normal for the object at that point calling `obj.normal_at(ph)` and uses relevant information
6. all the information is given to the shader that the object is using from the `shaders` module
7. `compute_shadow` gets the color for the shadow at that specific point
8. the final color given by the raytrace function is averaged with the AA samples of that pixel
9. the render function returns an array with all the pixel values for the screen and
10. that information is written into an image that is saved as output.jpg 