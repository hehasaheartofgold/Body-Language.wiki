**Woosung Park** | ESAD-orleans | DAD | Nouvelles Narrations Numériques 

***
The goal of this class was to create our own works using digital media.

Both the theme and the medium were open, and although it’s common to start by choosing a theme, I decided to choose the medium first.

I didn’t choose a specific medium right away, but I knew I wanted to create an interaction-based work and spent time thinking about what kind of interaction would be best.

I wanted the work to be accessible to anyone, so I avoided controllers or systems with predefined rules of operation.

While considering the simplest form of interaction, I thought of the 'body', and eventually decided to create a work that uses the body as the interface.

/

_L’objectif de ce cours était de créer nos propres œuvres en utilisant des médias numériques._

_Le thème comme le médium étaient libres, et même s’il est courant de commencer par choisir un thème, j’ai décidé de partir d’abord du médium._

_Je n’ai pas choisi un médium précis immédiatement, mais je savais que je voulais créer une œuvre basée sur l’interaction, et j’ai longuement réfléchi à la forme d’interaction la plus adaptée._

_Je voulais que le travail soit accessible à tout le monde, j’ai donc évité les manettes ou les systèmes nécessitant des règles d’utilisation prédéfinies._

***

While searching for a medium that would allow easy use of the human body, 


I discovered ml5, a p5.js-based machine learning library, and decided to work with it. 

/

_En cherchant un médium permettant d’utiliser facilement le corps humain, _

_j’ai découvert ml5, une bibliothèque de machine learning basée sur p5.js, et j’ai choisi de travailler avec elle._

[ml5js.org](https://ml5js.org/)



My first idea was a “comic effect.”
* The concept was that the camera detects a person and, whenever there is contact, a comic-style speech or effect bubble appears. 
* I also considered applying a stylized comic-book filter directly to the camera feed.

_Ma première idée était un « effet bande dessinée »._
* _Le concept était que la caméra détecte une personne et qu’à chaque contact, une bulle ou un effet de style bande dessinée apparaisse._
* _J’ai également envisagé d’appliquer un filtre bande dessinée stylisé directement sur le flux vidéo._


![09043174a63af669118dd86515f0963f](https://github.com/user-attachments/assets/880fd7b2-8d25-455d-8962-363b2b410afe)


***

Before getting into the work, I started studying p5.js using many tutorial videos and LLMs


https://editor.p5js.org/woosung/sketches/4auhhUVH-

https://editor.p5js.org/woosung/sketches/0F0NupZG9


During the process of studying, I realized that my original idea wasn’t much different from an Instagram filter.

![filtre-instagram](https://github.com/user-attachments/assets/f0d536cc-135c-477a-9606-92987cde2e28)

so I scrapped it and began searching for a new one. I wanted to include something more personal, and I decided to use my own situation — being an exchange student studying abroad — as the theme.

Then I came across a tutorial that used typography, and I thought I could connect it to the language issues I’ve been experiencing. That’s when I decided on my new topic.

***

### plan_hand 

* On the canvas, Korean sentences and French sentences float around.
* Using ml5’s handPose model, the hand is tracked.
* When the hand approaches, the French sentences slip away, and only the Korean sentences come closer.
* The Korean that approaches changes color, making it visually distinct from the French.

In Korean, there is an idiomatic expression that literally translates to “~~ doesn’t fit in my hands,” which means “something doesn’t go the way you want” or “you can’t quite grasp it.”
I used this expression to describe my current situation.

https://hehasaheartofgold.github.io/Body-Language/hand.html

***

# process

![tracking](https://github.com/user-attachments/assets/e23b856c-b3b0-42e1-8378-82631f66690b)

I first imported ml5’s Handpose model. Since it uses the webcam, I horizontally flipped the screen so that the movement appears like a mirror for the user’s convenience.

![hands](https://github.com/user-attachments/assets/11d2b353-17a8-433f-9752-f2b1c1f15b78)

I turned off the camera display and showed only the hand skeleton to increase the visibility of the hand.

![letters](https://github.com/user-attachments/assets/d7f8dddc-d4d6-4612-9045-d54a52bea711)

In the background, I arranged French and Korean sentences randomly.(The content of the sentences is based on things I will mainly be doing abroad.)

![test1](https://github.com/user-attachments/assets/8b0932fb-5e9a-48c9-86dd-6f5ef4c92cc8)

I then added interactions between the hand’s keypoints and the sentences.
* The French sentences move away when they get closer than a certain distance to a keypoint.
* Under the same condition, the Korean sentences move toward the keypoint.

![result1](https://github.com/user-attachments/assets/a5ffa7c4-f3b6-4c9c-8c3d-f7389d1eb4f2)
![result2](https://github.com/user-attachments/assets/c73d3f2f-474b-4915-929d-13147b97487b)


I increased the number of sentences and changed their colors to make the two languages harder to distinguish.
When they interact with the keypoints, their colors change, allowing them to be distinguished only at that moment.

***

I titled the work “Body Language” and planned another series using a different ml5 model.

### plan_body

* The ml5 bodySegmentation model detects the human body.
* The detected body is filled with Korean sentences, forming a silhouette.
* French sentences are placed in the background, floating freely.
* Korean sentences inside the silhouette push away nearby French sentences when they come within a certain distance.

# process

![parts](https://github.com/user-attachments/assets/3069488a-a56a-455b-bd08-07eae6bbe3b0)

![masktype](https://github.com/user-attachments/assets/33493cc9-b3bf-4379-9e94-b213420d3a25)

I imported ml5’s bodySegmentation model.
Although bodySegmentation can normally distinguish detailed body parts, this project did not require part-level separation, so I used the “person” mask type instead.

![body](https://github.com/user-attachments/assets/cc4c37de-ee96-48c9-be59-96332b4bbb04)

![Adobe Express - 화면 기록 2025-11-25 오후 2 00 14](https://github.com/user-attachments/assets/0e00467e-837e-4474-bdc6-25f2a1ae07e1)

I inverted the colors and replaced the white areas of the body on the canvas with Korean text.

![Adobe Express - 화면 기록 2025-11-25 오후 2 57 53](https://github.com/user-attachments/assets/f1314d80-b742-4ba3-8ea6-49b6631cc749)

To make the silhouette clear, I went through several rounds of adjustments.
(The sentences were taken from the same array used in the previous project.)

![Adobe Express - 화면 기록 2025-11-25 오후 4 24 30 (1)](https://github.com/user-attachments/assets/1f92ba33-aed7-4abc-8e1a-310fcbf76c90)

I placed French sentences randomly across the canvas and set them to move away whenever they came within a certain distance of the Korean text.


***

### combine to web

![body](https://github.com/user-attachments/assets/63384bb6-163a-4b26-b6f3-f15ad65a5b7c)

I combined the two works into a single web project. Since both pieces are based on p5.js, moving them to the web was straightforward.

[Body Language](https://hehasaheartofgold.github.io/Body-Language/index.html)

***

![ScreenRecording_12-01-2025 11-52-24_1-0010 중간](https://github.com/user-attachments/assets/259002d5-6162-4ca7-8955-28dcc3500e4c)
![ScreenRecording_12-01-2025 11-52-24_1-0009 중간](https://github.com/user-attachments/assets/9f236601-defd-4e52-9f31-5d74f947840e)

I designed the project to be responsive, taking mobile environments into consideration.







