<div align="center">
  <h1>Medito</h1>
  
<div align="center">

  <a href="https://github.com/meditohq/medito-app" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/GitHub%20Repository-black" alt="GitHub Repository" />
  </a>
  <a href="https://apps.apple.com/us/app/medito-meditation-wellness/id1500780518?ls=1" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Download%20on%20App%20Store-blue" alt="Download on App Store" />
  </a>

  <a href="https://play.google.com/store/apps/details?id=meditofoundation.medito&pli=1" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Download%20on%20Google%20Play-green" alt="Download on Google Play" />
  </a>
</div>

  <img src="https://www.calmsage.com/wp-content/uploads/2022/11/Meditation-App-1024x512.jpg" style="width: 70px;">
</div>

# 1. Chosen App

**Medito** is a free-forever meditation app, built by and for people with a non-profit philosophy. Its mission is to make meditation accessible to everyone, with no ads, no sign-ups, and no hidden costs.

## Key Features

- **100% Free Forever:** No ads, no subscriptions, and no hidden fees. Medito is designed to be accessible without any financial barriers.
- **Structured Meditation Courses:** Includes comprehensive beginner courses and a 30-day challenge to deepen your meditation practice.
- **Offline Mode:** Download meditation sessions to access them anytime, even without an internet connection.
- **Minimalist Design:** A clean, user-friendly interface with customizable options like background sounds, session duration, and voice selection.
- **Sleep Meditation Section:** Features relaxing sounds, sleep stories, and guided meditations to improve sleep quality.
- **Diverse Meditation Library:** Offers breathing exercises, walking meditations, mantra-based sessions, and targeted practices for stress, anxiety, pain management, and mood improvement.

## ⚙️ Technical Highlights

- **Cross-Platform Availability:** Available on both [iOS](https://apps.apple.com/us/app/medito-meditation-wellness/id1500780518?ls=1) and [Android](https://play.google.com/store/apps/details?id=meditofoundation.medito&pli=1).
- **Open Source:** The app’s codebase is openly available on [GitHub](https://github.com/meditohq/medito-app), allowing community contributions and transparency.
- **Lightweight Performance:** Optimized for fast load times and smooth operation, even on low-end devices.
- **No Tracking or Data Collection:** Strong privacy practices with no user data tracking, ensuring a secure meditation experience.
- **Offline Storage:** Securely stores downloaded content locally, minimizing data usage while maintaining high-quality audio.

## Revenue Model
GitHub Sponsors.

<img width="619" alt="Screenshot 2025-02-10 at 1 15 30 PM" src="https://github.com/user-attachments/assets/88177b1b-a348-4710-b014-67343fb589c4" />

## Popularity
The app has gained popularity due to its simplicity, high-quality content, and completely free nature, with a growing community of users worldwide of over 1 million.

<img width="1248" alt="Screenshot 2025-02-10 at 1 23 12 PM_new" src="https://github.com/user-attachments/assets/3e8eba7e-036d-4ad2-a7ff-5b012e3c7054" />


## Advantages

- **Free & Open Access:** No sign-in required, no ads, no subscriptions.
- **User-Friendly Interface:** Simple navigation with tabs to track meditation streaks.
- **Diverse Practices:** Guided meditations, sleep stories, breathing exercises, nature sounds, and mindfulness music.
- **Mental Health Support:** Emergency sessions tailored for managing stress, anxiety, fear, or grief.
- **Sleep Enhancements:** Includes a comprehensive sleep section with relaxing content.
- **Inclusive Content:** Special sections for teens, young adults, and beginners.

## Disadvantages

- **Confusing Menus:** Some users report the menu structure can be overwhelming at first.
- **Limited Emotional Tracking:** Lacks features to monitor emotional progress over time.
- **Inconsistent Session Lengths:** Some users wish for longer, more consistent recordings.

## Interesting Aspects

- **Community-Driven:** Developed and maintained by volunteers from around the world through the Medito Foundation.
- **Non-Profit Philosophy:** Focused solely on improving mental health, without commercial interests.
- **Data Privacy:** No user tracking, ensuring a secure and private meditation experience.
- **Global Reach:** Translated into multiple languages, making mindfulness accessible worldwide.

# 2. App Repository

**Name:** Medito  

**LINK:** [https://github.com/meditohq/medito-app](https://github.com/meditohq/medito-app)  

**Description:** Free meditation app developed with Flutter. Available on Android and iOS.  

**Commits:** 2394  

<img width="358" alt="Image" src="https://github.com/user-attachments/assets/f236869e-dad0-4318-be97-02970062ba5b" />


**Details:**  
Medito is an application primarily developed in Dart with Flutter, integrating support for both Android and iOS. Active development takes place in the `develop` branch, while the `master` branch has not been updated for three years. The project follows a well-organized modular structure, with separate repositories, services, and controllers. It has an active community and consistent contributors.

# 3. Business Questions

## Type 2
### Question 1: How many consecutive days has the user used Medito to meditate?
 - Possible data source: Usage data by the user, as every time they meditate using the app, the app can have new data about the latest meditation session.
-  How it is displayed on the mobile app: On the main menu, there is a fire icon resembling a streak. When clicked, it shows different user stats (even with the user not having to log into an account), including the current meditation streak the user has. <br>
<div align="center">
  <img src="https://github.com/user-attachments/assets/5285e193-9152-4d28-97c2-f26fc01ceb5d" width="300">
</div>



### Question 2: What meditation courses has the user already listened and completed?
 - Possible data source: Usage data by the user. When they finish listening to a meditation course, or when they slide the course's option from right to left, that specific course gets updated to an already completed status.
-  How it is displayed on the mobile app: On any meditation pack, courses that have already been marked as complete have a gray check mark on the right side of that course's button. <br>
<div align="center">
  <img src="https://github.com/user-attachments/assets/9f0610a1-aec8-402f-a9b3-6642164f9997" width="300">
</div>


## Type 4
### Question 1: At what hour do the most users connect to the app and use its services?
- Possible data source: Usage data by the user. When the user opens the app and opens any meditation course, Medito collects "the date, time, and duration of your sessions, the App version, what you tapped on, the content you accessed, what you listened to, and the route you took to navigate through the App."<sup>1</sup> With this information, data analysts can find out peak usage hours.
<br> <sup>1</sup> [Medito Privacy Policy](https://meditofoundation.org/privacy)
- How it benefits the user: These metrics allow the Medito Team to predict and scale their cloud services during peak usage hours and scale them down when user usage is low, saving on Cloud services costs.
