# <div align="center"> VAIL 2021 Reflections </div>

### Day 1 (02/08/21): 

Through this program I hope to learn more about the various machine learning libraries and how to utilize them to create innovative and impactful products. I hope to apply what I learn to the independent research I conduct on the applications of AI technology to improve student mental health. In addition, I hope to gain insightful information from industry professionals on how to best develop my career! 

<div align="center"> *** </div>

### Day 2 (02/09/21):

1. What is the difference between supervised and unsupervised learning?

Supervised and unsupervised learning differ in that supervised learning algorithms are trained using pre-labeled data while unsupervised learning algorithms train by assessing patterns and relationships in the training data. For example, a supervised learning algorithm would be if you give a model a set of images that are labelled as cat or dog, and then, after training it on those images, you ask it to predict if an image is a cat or dog. Unsupervised machine learning would be if you ask an algorithm to determine friend groups based on social media pictures. Supervised learning usually involves an algorithm that has to predict a value of 1 or 0, but nothing in between. Unsupervised learning can predict values on a spectrum and tell you the likelihood of something having some value.

2. Describe why the following statement is FALSE: Scikit-Learn has the power to visualize data without a Graphviz, Pandas, or other data analysis libraries.

The statement "Scikit-Learn has the power to visualize data without a Graphviz, Pandas, or other data analysis libraries." is false because Scikit-Learn cannot visual data. Scikit-Learn is focused on machine learning, in other words data modelling. That means that it does not concern itself with loading, handling, manipulating, or visualizing data. In order to do any of those things, you will need to utilize libraries such as NumPy and Pandas.

Code: [Intro_to_Scikit_Learn.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Intro_to_Scikit_Learn.ipynb)

<div align="center"> *** </div>

### Day 3 (02/10/21):

1. What are “Tensors” and what are they used for in Machine Learning?

A tensor is the mathematical representation of a physical entity that may be characterized by **magnitude** and **multiple directions**. It is also a type of data structure. They can be represented by an array of numbers. They are commonly referred to as multidimensional arrays. Tensors are assigned ranks based on how many dimensions the tensor represents. Since tensors are multi-dimensional, they are very useful in ML. ML usually involves multi-dimensional data that can be hard to code and visual, but with tensors it becomes easier to do so.

2. What did you notice about the computations that you ran in the TensorFlow programs (i.e. interactive models) in the tutorial?

I noticed that you must define the loss function before training the model. This is because the loss must be calculated prior to the execution of the optimizer since the optimizer is seeking to minimize loss. I also noticed that when calculating the loss value, it is computing mean loss across the dimensions of a tensor.

Code: [tensorflow_tutorial.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/tensorflow_tutorial.ipynb)

<div align="center"> *** </div>

### Day 4 (02/11/21):

**The Problem -** 
In the time that I have spent as a high school student, I have come to appreciate the diverse talents and abilities of my fellow classmates within the classroom. But as I reflect on the many classes I have taken and various teachers that I've had, I now realize that different students thrived during different lessons. And there were times where I had classes where some of the students in my class enjoyed a particular teaching method, other students enjoyed another method, and the rest might've enjoyed something else. As a student, it is easy for me to pick up on these nuances because I have spent the last 10 years learning alongside the same peers. But for teachers who meet new students every trimester and teach 5 different classes, they don't have the time to invest in getting to know each individual student. Class sizes in public schools have been increasing in recent years. On average, high school classes have around 21 students with only one teacher. In addition, those students have varying learning styles making it difficult for the teacher to tailor lessons to each individual student. Lack of proper engagement with lessons and teaching methods can stifle the potential of a student.  

**The Solution -**
To assist teachers with analyzing individual student engagement with different lessons and teaching methods, we can use computer vision to assess the facial expressions and emotions of each student. Using a camera to collect data, that data can be put through a convolutional neural network that can assess the image by breaking it into small squares of pixels and analyzing those groups to see if the student's expression is that of engagement or boredom. By using a CNN, the processing occurs faster and it lowers the risk of overfitting. CNN's can allow for generalization of what facial structure should look like when expressing a certain level of engagement. In addition using a CNN means we can make it a recurrent neural network, so that it learns off of previous data.

**The Data -**
Although you would want to collect data specific to the students you are working with, in most cases you will be collecting data of students making various expressions of emotions. This dataset include images of diverse people expressing 7 different emotions that can all be used to assess engagement levels.

https://www.kaggle.com/aadityasinghal/facial-expression-dataset 

<div align="center"> *** </div>

### Day 5 (02/12/21):

Code: [Sarcasm_detection.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Sarcasm_detection.ipynb)

<div align="center"> *** </div>

### Day 8 (02/15/21):

Today I learned about how confusion matrices can be used to better evaluate the performance of your ML model. It gives you insight not only into the errors being made by your classifier but more importantly the types of errors that are being made. I also observed how training a CNN model on more data can better improve the accuracy and performance of the model. When comparing the confusion matrices of the tutorial model vs the full data model, I see that the full data model was able to accurately predict more images.

Code: [Convolutional_Neural_Network_(CNN)_Tutorial.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Convolutional_Neural_Network_(CNN)_Tutorial.ipynb)

<div align="center"> *** </div>

### Day 9 (02/16/21):

1. How do you think Machine Learning or AI concepts were utilized in the design of this game?

I think ML concepts were used in the collection of data. The game stored the decisions we made about each person we hired and rejected. It then used that data and combined it with the data from a larger tech company. It did this because the model will not train properly if it only uses the few data it collected from me. The newly created dataset was used to train an ML algorithm that automatically classified CVs. The issue with this method of training is the biases I had when making decisions on who to hire is now reflected in the ML algorithm. The game was designed to purposely have less successful blue candidates for us to choose from. That means our data is skewed so that it seems we prefer orange candidates. The model notices this and uses that information to make decisions on its own even if the blue candidates might be highly qualified. The game utilizes intentional algorithmic bias to teach us that if we don't take precautionary actions, we may unintentionally implement our personal biases into the data.

2. Can you give a real-world example of a biased machine learning model, and share your ideas on how you make this model more fair, inclusive, and equitable? Please reflect on why you selected this specific biased model.

Skin cancer detection algorithms have been shown to be biased towards lighter skin tones. This is because the majority of training data used for the models are images of skin lesions on lighter skinned people. Very few images of darker skin tones are used to train these models. As a result, the algorithm is more successful at accurately diagnosing lighter skinned patients as opposed to those with darker skin. A simple solution to this problem would be to expand the training data to include darker skin tones. They may also need to add more features of the skin lesion to evaluate because it may be harder to make conclusions based solely on color when analyzing lesions on darker skin tones. I chose this biased model because I believe as the medical field advances, and begins to integrate more technology to aid in preliminary diagnosis, it is important to ensure that this technology is equally accessible and beneficial to everyone. If the algorithm is not displaying the same level of accuracy for all skin tones then it is only useful for those that it can accurately predict, thus making it essentially inaccessible to others.

<div align="center"> *** </div>

### Day 10 (02/17/21):

**Succinctly list the differences between a Convolutional Neural Network and a Fully Connected Neural Network. Discuss layers and their role, and applications of each of the two types of architectures.**

Fully connected neural networks are the classic neural network architecture, in which all neurons connect to all neurons in the next layer. CNNs are special neural networks that enable deep learning for computer vision. They are especially used for image recognition. The classic neural network architecture was found to be inefficient for computer vision tasks because images represent a large input for a neural network since they have thousands of pixels and up to 3 color channels. In a classic fully connected network, this requires a huge number of connections and network parameters. CNNs leverage the fact that an image is composed of smaller details, or features, and creates a mechanism for analyzing each feature in isolation, which informs a decision about the image as a whole. A Fully Connected layer is a part of a CNN, but it differs from a fully connected neural network. The fully connected layer drives the final classification decision by taking the output of the convolution/pooling layers and predicting the best label to describe the CNN input. The first layer in a CNN is usually the convolutional layer. This layer scans the image in groups to create a feature map that predicts the class to which each feature belongs. Following that comes the pooling layer which is used to downsample the feature data so it only keeps the important information. Afterwards, the data is flattened through a fully connected input layer which converts the previous feature data into a vector data structure. The output of this layer is passed into the first fully connected layer, which acts like a layer in a fully connected nn. 

<div align="center"> *** </div>

### Day 11 (02/18/21):

Today, I worked through a tutorial that explored the effects of depth and layer width on a model's performance. I also developed a CNN for classifying MNIST datasets. I played around with different variations of the model to determine which model architecture produced the best results. I learned how when building a neural network model, you should mess around with variations in depth, layer width, and overall model architecture to see which combination produces the most accurate predictions. I wonder how you know you've found the best combination. Is that just a decision you come to on your own after trying a certain amount of combinations with little improvements being seen?

Code: [MNIST_Diff_NN.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/MNIST_Diff_NN.ipynb), [MNIST_CNN_Model.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/MNIST_CNN_Model.ipynb)

<div align="center"> *** </div>

### Day 12 (02/19/21):

I did more practice with Image Classification. This time I developed a CNN to classify images as dog or cat. I learned more about data preprocessing methods, such as data prefetching and data augmentation which is used to expand small datasets so there is more varied images to train off of. Google Colab took a long time to run each training epoch, so I reduced the number of epochs to 5. Even after doing this, training still took about 2:30 mins per epoch due to the large image size of the inputs. When I have time I would like to go and train other variations and combinations of parameters and layer architecture to see if I can find one that performs better.

Code: [Cats vs Dogs Image Classifier](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Cats_vs_Dogs_ImgClassifier.ipynb)  

<div align="center"> *** </div>

### Day 15 (02/22/21):

I learned more about data augmentation for image classification models by building a gender classification CNN model. I also now have a better understanding of the purpose of KFold validation. I think there was something wrong with the graphs that were plotted to visualize loss trends. I believe Jason mentioned something about also having a problem, but for him it resolved itself. I will try again later to see if the graphs will plot correctly.

Code: [Gender Classification Model](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Gender_Classification_Model.ipynb)

<div align="center"> *** </div>

### Day 16 (02/23/21):

**Write a reflection piece on the advantages of the Rectified Linear activation function, along with one use case.**

The rectified linear activation function (ReLU) is the most common function used for hidden layers. People opt to use this function because it is simple to implement and effective at overcoming the limitations presented by other activation functions. Most importantly, it is less susceptible to vanishing gradients which prevent deep models from being trained. The vanishing gradient describes the situation where a deep multilayer feed-forward network or a recurrent neural network is unable to propagate useful gradient information from the output end of the model back to the layers near the input end of the model. When using the ReLU activation function, it is good to use a "He Normal" or "He Uniform" weight initialization and normalize data prior to training. ReLU will output the input directly if it is positive, otherwise, it will output zero. ReLU is commonly used as the activation function of choice for CNNs. If you were making a ML algorithm to classify dog and cat images, then you would use ReLU as the activation function for your NN's hidden layers.  

<div align="center"> *** </div>

### Day 17 (02/24/21):

I learned about loss functions and their purpose in the model. I had been using them in previous models and had a general understanding of their purpose. I now know the difference between the various loss functions and when to use which one. The code itself was very easy to write and understand because it is very similar to previous models I have built. The models also trained faster because this was not an image classifier, so that was nice. The major thing I learned today was about regularization techniques and how it helps to reduce over-fitting. My code follows the tutorial closely except I imported the functions from tensorflow, rather than keras. 

Code: [House_Prices_CNN_Model.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/House_Prices_CNN_Model.ipynb), [House_Prices_CNN_Model_Regularization_.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/House_Prices_CNN_Model_Regularization_.ipynb)

<div align="center"> *** </div>

### Day 18 (02/25/21):

I learned more about overfitting and how to mitigate it through regularization. I also learned which regularization methods work for which kinds of models. In the tutorial, they concluded dropout layers would be the best method of regularization, but I found that L2 Regularization worked better in some cases. Also, I went back to the Day 17 House Prices CNN Model and tested it using Mean Squared Error as the loss function. I saw that training loss was significantly reduced in comparison to using binary crossentropy.

Code: [Airline_Sentiment_Model](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Airline_Sentiment_Model.ipynb), [House_Prices_CNN_Model_MSE](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/House_Prices_CNN_Model_MSE.ipynb)

<div align="center"> *** </div>

### Day 19 (02/26/21):

I learned about upsampling and autoencoders and how both are used in GANs. GANs are Generative Adversarial Networks which are an architecture for neural networks for training a generative model. GANs use upsampling to do the inverse of what a pooling layer in a CNN would do. It outputs an image that is more dense and detailed. You can also used a transposed convolutional layer to transform a small input into a large image output. Autoencoders utilize both downsampling (pooling) and upsampling to produce outputs that are variations of the original input data. The data produced is then pinned against the original data, and the model has to predict which image is the original. Autoencoders are commonly used to train networks to ignore or better predict noisy data. I am still a little confused on what exactly a Variational autoencoder (VAE) does. I had a few bugs with my code for that autoencoder, so that may be why my understanding of it is a little fuzzy.

Update (03/02/21): I resolved the bugs in the VAE code. I also have a better understanding of what a VAE does.

Code: [Upsampling_Transpose_Tutorial.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Upsampling_Transpose_Tutorial.ipynb), [Autoencoders_Tutorial.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Autoencoders_Tutorial.ipynb)

<div align="center"> *** </div>

### Day 22 (03/01/21):

Due to the open-endedness of today's curriculum, I decided to explore Named Entity Recognition a little more. During the talk on Tuesday (03/02), the speaker talked about how Snap uses NER to extract information from Snap messages and stories. I wanted to see how that worked in action, so I used a dataset of Amazon reviews and the Flair open source NLP library to add entities to the reviews. Although Amazon reviews are not the most likely application for this technique of information extraction, it was useful in helping me wrap my mind around exactly how NER works. In addition, the dataset I used was from Hugging Face, so I also was able to learn how to import and use a dataset from their library.  

**Ethical Implications of Big NLP Models -**   
Big NLP models can have significant societal impacts, but with big power comes big responsibility. There is a reason the full GPT-2 model is not publicly available for usage. While these models can assist with writing, international communication, and speech recognition they also have a flip side where they can be used to create fake news articles, abusive/offensive content, and even impersonate people. Take Microsoft's Tay for example, within a day of launching the bot had become corrupted with bias and toxicity. Tay was trained using the online conversations it had with the public. That means it was constantly being fed new data to use as training data. GPT-3, the latest version of GPT, is said to have learned from the Tay affair, but seeing as how most of its data comes from online sources there is no way to guarantee the elimination of inherent bias in the texts. This issue of inherent bias makes it very risky to use big NLP models, but many AI researchers are working on finding a solution.  

Code: [Named_Entity_Recognition_NLP_project.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Named_Entity_Recognition_NLP_project.ipynb)

<div align="center"> *** </div>

### Day 23 (03/02/21):

Today I learned how to implement a basic emotion recognition model using tensorflow and opencv. This was a great opportunity to learn more about the opencv library and its capabilities. By directly uploading the files into the colab session rather than loading the data from drive, I was able to reduce the training time to approximately 20 secs per epoch. But I encountered issues when trying to run the program with my laptop's webcam. I was unable to resolve those issues, so I instead used stock images for testing the emotion detection and it worked as intended. My model seemed to struggle identifying neutral or subtle emotions but that could be a result of me reducing the number of epochs from 25 to 15.

Code: [Emotion_Detection_OpenCV.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Emotion_Detection_OpenCV.ipynb)

<div align="center"> *** </div>

### Day 24 (03/03/21):

Today I learned how to use a model to recognize emotion in speech. It would be interesting to see how we could potentially incorporate this into DriveAID.

Code: [Speech_Emotion_Analyzer.ipynb](https://github.com/AnusreeChittineni/VAIL_2021/blob/main/Speech_Emotion_Analyzer.ipynb)


