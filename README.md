# Texture-Material-Segmentation-Web-App

Clustering-Based Image Segmentation using Flask

This project demonstrates texture and material segmentation using unsupervised clustering techniques. A Flask-based web application allows users to upload an image and visually compare the original image with the segmented output.

Project Overview :

Upload an image through a web interface

Extract color and texture features (RGB + LBP)

Apply K-Means clustering for segmentation

Display original and segmented images side-by-side

This project is useful for understanding computer vision, image segmentation, and clustering-based methods.

Core Concepts Used :

Image preprocessing

Texture feature extraction (Local Binary Patterns – LBP)

Unsupervised learning (K-Means clustering)

Flask web application

Visualization of segmentation results

Tech Stack :

Python

Flask

OpenCV

NumPy

Scikit-learn

Scikit-image

HTML & CSS

How It Works  :

User uploads an image

Image is converted to RGB and grayscale

Texture features are extracted using LBP

Features are clustered using K-Means

Segmented image is generated and displayed

Applications :

Material classification

Surface defect detection

Industrial inspection

Image analysis & computer vision learning

Future Enhancements :

Add user-controlled number of clusters

Support multiple clustering algorithms (Mean Shift, DBSCAN)

Improve UI with Bootstrap

Download segmented image option
 
Author :
 
Alexander Roy
