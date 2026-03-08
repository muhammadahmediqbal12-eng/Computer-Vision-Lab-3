# Computer-Vision-Lab-3
Summary of Visual Outcomes
After applying various image processing techniques to the /content/xy.PNG image, simulating different scenarios, here is a summary of the visual outcomes:

Contrast Stretching (simulating low-contrast grayscale image):

The original image likely appeared dull or flat due to a narrow range of pixel intensities.
Contrast stretching effectively expanded the pixel intensity range, making the image brighter and enhancing the distinction between light and dark areas. The overall visibility and detail were improved.
Histogram Equalization (simulating general grayscale image and X-ray image):

General Histogram Equalization: This method redistributed the pixel intensities more evenly across the entire range. It typically resulted in a significant increase in contrast, making details in both dark and bright regions more apparent. For images with a narrow histogram concentrated in certain areas, this method effectively spread out the intensities.
X-ray Simulation: For a low-contrast X-ray image, histogram equalization was particularly effective in revealing hidden structures and subtle details that were not easily visible in the original. It made the image appear sharper and more diagnostic by increasing the overall dynamic range.
Gamma Correction (simulating general image and satellite image):

Gamma = 2.2 (darkening/reducing brightness): When gamma was greater than 1 (e.g., 2.2), the image appeared darker, reducing the intensity of mid-tones and highlights. This could be useful for images that are initially too bright.
Gamma = 0.5 (brightening/increasing brightness for satellite images): When gamma was less than 1 (e.g., 0.5), the image became noticeably brighter, especially in the darker regions. This was beneficial for enhancing details in underexposed or dark areas of satellite images, making features like landforms or shadows more distinct.
CLAHE (Contrast Limited Adaptive Histogram Equalization) (simulating scanned document):

CLAHE proved highly effective for scanned documents. Unlike global histogram equalization, CLAHE processes images in small regions, preventing over-enhancement in homogenous areas and preserving local contrast.
The enhanced scanned document showed improved readability of text and clearer distinction of lines or features, without introducing excessive noise or artifacts often seen with global equalization.
Combined Contrast Stretching and Gamma Correction (simulating foggy road image):

For a foggy road image, the combination of contrast stretching followed by gamma correction (gamma < 1) was effective. Contrast stretching first expanded the overall intensity range, reducing the 'flatness' caused by fog.
Subsequently, applying a brightening gamma correction further helped to penetrate the 'fog' by increasing the intensity of darker, obscured regions, revealing more details of the road and surroundings. The result was a clearer, less hazy image.
