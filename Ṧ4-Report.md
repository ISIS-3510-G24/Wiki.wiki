# 1. UniMarket's Value Proposition

## Core Value Proposition

UniMarket is a **community-driven platform** that revolutionizes campus commerce by connecting university students through a secure, efficient, and intuitive marketplace specifically designed for academic needs. Our implemented features and business model create value through:

<p align="center">
    <img src="https://github.com/user-attachments/assets/b5a4f421-5899-45ae-a64f-855c7c9d3b7e" width="60%">
</p>

## Value Proposition Elements Based on Implemented Features

### 1. Intuitive Academic Commerce
Our implemented features like the **Explore Screen**, **Find & Offer functionality**, and **QR-based transactions** create a seamless marketplace experience tailored specifically for university students. The LiDAR measurement tool allows precise product measurements, enhancing trust in listings.

### 2. Trust & Security
Features such as **Bluetooth proximity detection** for in-person exchanges, **QR-based delivery validation**, and **order tracking** create a secure ecosystem where students can transact with confidence. Our system for highlighting unanswered messages (waiting for 13+ days) ensures responsive sellers and builds buyer trust.

### 3. Personalized Discovery
The **AI-powered product search with Algolia**, **location-based recommendations**, and **major-specific filters** allow students to find exactly what they need based on their academic profile and physical location. Analysis of our search performance shows impressive response times (averaging 1ms), ensuring students can quickly find relevant academic materials.

<img width="1033" alt="Captura de pantalla 2025-04-25 a la(s) 9 00 59 p m" src="https://github.com/user-attachments/assets/c82bac80-f1f4-4606-a4ed-df638a458bd9" />

### 4. Convenience & Efficiency
Our **voice-powered "Finds" creation** and **gallery upload for "offer" creation** streamline the listing process, while our **cached search results** and **eventual connectivity strategies** ensure the app remains functional even with poor internet connections.

## Value Justified by Business Questions

Our implemented business questions have directly shaped our value proposition:

1. **Search Performance Metrics (Type 1 BQ)**: Our search performance analysis shows "1ms average" response times "even during peak days like April 4–5", confirming that "the AI search remains stable under load, ensuring uninterrupted discovery for users seeking academic or creative products."

2. **Peak Hours Analysis (Type 2 BQ)**: By analyzing "which are the times when users purchase orders with the most frequency", we've optimized user notifications during peak hours, showing users pop-ups to "encourage them to complete orders before stock runs out due to high traffic."

3. **Unanswered Messages Analysis (Type 2 BQ)**: Our feature that highlights messages going unanswered for too long helps "sellers avoid losing potential buyers due to unanswered messages." When sellers don't respond promptly, the system visually flags these conversations with warnings like "Waiting for 13 days – This message requires your urgent attention," which "prompts sellers to act quickly and re-engage with interested buyers, increasing the chances of closing a sale."

4. **Wishlist Conversion Analysis (Type 3 BQ)**: Our analysis of "what percentage of products that were liked/wishlisted were actually purchased by the same customer" provides insights about the wishlist feature's relevance, helping us understand how users benefit from this functionality.

## Revenue Model Justification

<img src="https://github.com/user-attachments/assets/d94799bf-b5ed-46b0-a2bc-f435ef0d0e33" width="60%">

Our implemented features support multiple revenue streams:

1. **Transaction Fees**: Our robust QR-based transaction system and secure payments support a sustainable commission structure.

2. **Sponsored Listings**: The AI-powered search and analytics pipeline provide data that allows sellers to make informed decisions about promoting their listings.

3. **Analytics & Data Services**: Our comprehensive data collection on user behavior, especially around product searches and category popularity, creates valuable insights for university departments and partner brands.

## Eventual Connectivity Solutions

Our value proposition is strengthened by robust eventual connectivity strategies:

1. **QR Code Generation**: When a seller has no connectivity but "previously checked the 'Validate a product delivery (Seller)' menu, the data needed to generate a QR code is saved locally on the device's cache, so that it can generate the validation QR without connection to the remote database."

2. **Offline Authentication**: Our system stores credentials securely using iOS Keychain, so "if the device detects that it is not connected to the internet, it will attempt to login using the locally stored credentials" and inform users they can "use the app while offline, but some features may be limited."

3. **Order Processing During Connectivity Loss**: When updating order status during network outage, "the device's camera scans the QR code and detects it is offline, it will queue into Hive's local storage a request to the database to update the order status to delivered." Once connectivity returns, the system automatically processes these queued updates.

## Conclusion

UniMarket delivers exceptional value to university students by solving real problems in academic commerce. Our implemented features, guided by data-driven business questions and supported by robust technical solutions, create a platform that is:

- **Cost-Effective**: Reducing academic expenses through peer-to-peer transactions  
- **Time-Saving**: Using AI and location-based features to streamline discovery  
- **Secure & Trustworthy**: Leveraging technology to build a reliable marketplace  
- **Resilient**: Working even in challenging connectivity environments  
- **Sustainable**: Creating revenue that ensures long-term platform viability

The data collected through our analytics pipeline validates our approach and guides continuous improvement of our value proposition to university students.

# Sprint 4 Conclusion: Our UniMarket Journey

## Final Reflections

As we conclude Sprint 4 and with it, our development journey for UniMarket, we look back with pride at what we've accomplished together. This final sprint represented the culmination of our collective vision—a community-driven platform that revolutionizes campus commerce while upholding the highest ethical standards.

## Key Achievements of Sprint 4

In this final iteration, we focused on reinforcing UniMarket's foundation through:

1. **Enhanced Analytics Implementation**: We optimized our analytics pipeline to deliver meaningful insights while maintaining our commitment to performance excellence, as evidenced by our "1ms average" response times even during peak usage periods.

2. **Comprehensive Micro-optimizations**: We meticulously refined our codebase and user interface elements, ensuring that every interaction with UniMarket feels responsive and intuitive. These small but significant improvements collectively transform the user experience.

3. **Robust Eventual Connectivity Strategies**: Understanding the critical importance of accessibility in university environments, we expanded our EC strategies to ensure core functionalities remain available regardless of connectivity challenges. Particular attention was paid to sensitive processes like payments and order validation.

4. **Security Enhancements**: We implemented additional security layers throughout the platform, with special focus on our QR-based transaction system and user authentication processes, ensuring that user trust is never compromised.

## UniMarket's Legacy

What began as an ambitious project has matured into a fully-realized platform that addresses genuine needs within university communities. UniMarket now stands as a testament to what can be achieved when technical excellence is guided by ethical considerations and user-centered design principles.

Our implemented value proposition has been validated through robust testing and analytics, confirming that we've created a platform that is:

- **Inclusive and Accessible**: Working seamlessly for all students regardless of connectivity limitations
- **Secure and Trustworthy**: Protecting sensitive transactions and user data even in challenging environments
- **Efficient and Responsive**: Delivering exceptional performance through careful optimization
- **Community-Focused**: Facilitating meaningful connections through academic commerce

## Looking Forward

While this marks the end of our formal development sprints, we believe that UniMarket has the potential to continue evolving and growing. The foundation we've established—both technically and ethically—provides a solid platform for future enhancements.

We extend our sincere gratitude to everyone who has supported this journey, from our mentors and advisors to the university community members who provided invaluable feedback. Your insights have been instrumental in shaping UniMarket into the exceptional platform it is today.

As we close this chapter, we do so with confidence that UniMarket will make a meaningful difference in campus communities, simplifying academic commerce while fostering connections between students.

*— The UniMarket Development Team*
