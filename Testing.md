For functional testing, we use cypress.

Given that the code is cloned locally, and the packages are installed (see the README), run `npm run test`, to run tests.

The `image-upload` test will fail, and that is because there is no "source.tif" or "crop.tif" supplied in cypress/fixtures.

To create your own testing images, we recommend using ImageJ's Fiji.

A simple process would be:

1. Open a sample 3D tif
2. Select a slice of the tif to use
3. Use `Image > Duplicate` and enter the slice range you'd like (1 layer = x-x, where x is the desired layer)
4. Save that image as a tif
5. Make a rectangle selection from that image
6. Use `Image > Duplicate`, and save the result as a tif
7. Rename them to "source.tif" and "crop.tif" respectively.
8. Move them into cypress/fixtures
9. Run the tests!

