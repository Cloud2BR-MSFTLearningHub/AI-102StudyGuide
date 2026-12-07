# Computer Vision & Natural Language Processing: Sample Questions and Answers

> **Historical study material:** Microsoft retired AI-102 on June 30, 2026. Questions and answers on this page may also describe retired services or outdated product behavior. See the [official AI-102 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-102) and [current AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103); their objectives differ.

> **Note**
>
> The questions and answers provided in this study guide are for practice purposes only and are not official practice questions.
> They are retained for historical learning and cannot prepare you for an active AI-102 exam.
> For additional preparation materials and the most up-to-date information, please refer to the [official Microsoft documentation](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-engineer/?practice-assessment-type=certification#certification-prepare-for-the-exam).

> **Service lifecycle:** LUIS retired March 31, 2026, and QnA Maker retired October 31, 2025. [Custom Vision is planned to retire September 25, 2028](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview). The references to these products below are historical; see [LUIS migration guidance](https://learn.microsoft.com/en-us/previous-versions/azure/ai-services/luis/what-is-luis) and [QnA Maker guidance](https://learn.microsoft.com/en-us/previous-versions/azure/ai-services/qnamaker/overview/overview).

> - Implement computer vision solutions <br/> 
> - Implement natural language processing solutions

<details markdown="1">
<summary><b>List of References </b> (Click to expand)</summary>

- [Microsoft Certified: Azure AI Engineer Associate](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-engineer/) - Historical overview of the AI-102 certification, including skills measured and exam details.
- [Study Guide for Exam AI-102: Designing and Implementing an Azure AI Solution](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-102) - Historical study guide with topics covered in the exam and links to additional resources.
- [Current AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103) - Current objectives differ from AI-102.

</details>

<details markdown="1">
<summary><b>List of questions/answers </b> (Click to expand)</summary>

- [Q1: Making a Direct API Request Using Smart Cropping Feature](#q1-making-a-direct-api-request-using-smart-cropping-feature)
- [Q2: Ensuring Completion of OCR Operation Using Computer Vision Client Library](#q2-ensuring-completion-of-ocr-operation-using-computer-vision-client-library)
- [Q3: Managing Access in Language Understanding LUIS](#q3-managing-access-in-language-understanding-luis)
- [Q4: Provisioning a QnA Maker Service](#q4-provisioning-a-qna-maker-service)
- [Q5: Implementing Sentiment Analysis in Customer Feedback System](#q5-implementing-sentiment-analysis-in-customer-feedback-system)
- [Q6: Building a Model for an iOS App to Identify Animals](#q6-building-a-model-for-an-ios-app-to-identify-animals)
- [Q7: Configuring an App for Vision Impaired Users](#q7-configuring-an-app-for-vision-impaired-users)
- [Q8: Training a Custom Form Recognizer Model](#q8-training-a-custom-form-recognizer-model)
- [Q9: Regenerating an API Key](#q9-regenerating-an-api-key)
- [Q10: Creating a Text Analytics Resource](#q10-creating-a-text-analytics-resource)
- [Q11: Deploying Text Analytics API Container](#q11-deploying-text-analytics-api-container)
- [Q12: Updating a Computer Vision Resource](#q12-updating-a-computer-vision-resource)
- [Q13: Language Understanding Model](#q13-language-understanding-model)
- [Q14: Building a Multilingual Chatbot with Sentiment Analysis](#q14-building-a-multilingual-chatbot-with-sentiment-analysis)
- [Q15: Implementing Image Classification with Custom Vision](#q15-implementing-image-classification-with-custom-vision)
- [Q16: Exporting a Custom Vision Model for Offline Use](#q16-exporting-a-custom-vision-model-for-offline-use)
- [Q17: Analyzing Image Using Computer Vision Client Library](#q17-analyzing-image-using-computer-vision-client-library)
- [Q18: Implementing Real-Time Sentiment Analysis in a Customer Feedback System](#q18-implementing-real-time-sentiment-analysis-in-a-customer-feedback-system)
- [Q19: Recognizing Employees' Faces Using the Face Recognition API](#q19-recognizing-employees-faces-using-the-face-recognition-api)

</details>

> **Tip**
>
> **Computer Vision Services:**

| Service | Use Case | Key Features |
|---------|----------|--------------|
| **Computer Vision** | General image analysis | OCR, image analysis, smart cropping, thumbnails |
| **Custom Vision** | Custom image classification/detection | Train custom models, export for offline use |
| **Face** | Face detection and recognition | Face detection, identification, verification |
| **Form Recognizer** | Document processing | Extract text, tables, key-value pairs from forms |

> **Tip**
>
> **Natural Language Processing Services:**

| Service | Use Case | Key Features |
|---------|----------|--------------|
| **Text Analytics** | Text analysis and insights | Sentiment analysis, key phrase extraction, language detection |
| **Language Understanding (LUIS)** | Intent recognition | Build conversational AI, understand user intents |
| **QnA Maker** | Knowledge base chatbots | Create FAQ bots, question-answer pairs |
| **Translator** | Text translation | Multi-language translation, document translation |

> **Tip**
>
> **Computer Vision API Endpoints:**

| Endpoint | Purpose | Parameters |
|----------|---------|------------|
| **analyze** | General image analysis | visualFeatures, details, language |
| **ocr** | Optical character recognition | language, detectOrientation |
| **read** | Modern OCR for text extraction | language (async operation) |
| **generateThumbnail** | Smart cropping thumbnails | width, height, smartCropping |
| **describe** | Image description generation | maxCandidates, language |

> **Tip**
>
> **Text Analytics Capabilities:**

| Feature | Description | Output |
|---------|-------------|--------|
| **Sentiment Analysis** | Determine emotional tone | Positive, Negative, Neutral + confidence |
| **Key Phrase Extraction** | Identify important phrases | List of key phrases |
| **Language Detection** | Identify text language | Language code + confidence |
| **Named Entity Recognition** | Extract entities | People, places, organizations, etc. |

> **Tip**
>
> **Custom Vision Project Types:**

| Project Type | Use Case | Output |
|--------------|----------|--------|
| **Classification** | Categorize entire images | Single or multiple tags per image |
| **Object Detection** | Find and locate objects | Bounding boxes with labels |
| **Multi-class** | One tag per image | Single category assignment |
| **Multi-label** | Multiple tags per image | Multiple category assignments |

> **Tip**
>
> **Custom Vision Domains:**

| Domain | Use Case | Optimization |
|--------|----------|--------------|
| **General** | Wide variety of images | Balanced performance |
| **General (compact)** | Mobile/edge deployment | Smaller model size |
| **Food** | Food and dishes | Food-specific features |
| **Landmarks** | Buildings and monuments | Landmark recognition |
| **Retail** | Products and items | Retail-specific features |

> **Tip**
>
> **Form Recognizer Supported Formats:**

Document Intelligence limits and supported formats vary by model, API version, and tier. Consult the current [service limits](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/service-limits).

> **Tip**
>
> **Azure AI Services Authentication:**

| Method | Use Case | Security Level |
|--------|----------|----------------|
| **Subscription Key** | Simple API access | Basic |
| **Azure AD Token** | Enterprise applications | High |
| **Managed Identity** | Azure services | Highest |
| **Service Principal** | Application authentication | High |

## Q1: Making a Direct API Request Using Smart Cropping Feature

The former curl example mixed incompatible request options and should not be used. Consult the current [Image Analysis documentation](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis) for supported APIs and request formats.

## Q2: Ensuring Completion of OCR Operation Using Computer Vision Client Library

Polling should include an asynchronous delay and handle failure and cancellation before accessing results. Displaying status alone does not wait for completion. Consult the relevant SDK documentation for the API version used.

## Q3: Managing Access in Language Understanding (LUIS)

> You are building a language model by using a Language Understanding (classic) service. You create a new Language Understanding (classic) resource. You need to add more contributors. What should you use?

- [ ] a conditional access policy in Azure Active Directory (Azure AD) ❌: `This is incorrect because a conditional access policy is used to control access to resources based on conditions, not for adding contributors.`
- [ ] the Access control (IAM) page for the authoring resources in the Azure portal ✅: `This is correct because the Access control (IAM) page for the authoring resources is where you can manage roles and add contributors to the Language Understanding (classic) resource.`
- [ ] the Access control (IAM) page for the prediction resources in the Azure portal ❌: `This is incorrect because the Access control (IAM) page for the prediction resources is used for managing access to prediction resources, not for adding contributors to the authoring resources.`

## Q4: Provisioning a QnA Maker Service

> You plan to provision a QnA Maker service in a new resource group named RG1. In RG1, you create an `App Service plan` named AP1. Which two Azure resources are automatically created in RG1 when you provision the QnA Maker service? 

- [ ] Language Understanding ❌: `This is incorrect because Language Understanding (LUIS) is not automatically created when provisioning a QnA Maker service.`
- [ ] Azure SQL Database ❌: `This is incorrect because an Azure SQL Database is not automatically created when provisioning a QnA Maker service.`
- [ ] Azure Storage ❌: `This is incorrect because Azure Storage is not automatically created when provisioning a QnA Maker service.`
- [ ] Azure AI Search ✅: `This is correct because Azure AI Search is automatically created to index and search the QnA Maker knowledge base.`
- [ ] Azure App Service ✅: `This is correct because an Azure App Service is automatically created to host the QnA Maker service.`

## Q5: Implementing Sentiment Analysis in Customer Feedback System

> You are developing a customer feedback system that will analyze text feedback from users. You need to implement sentiment analysis to determine the overall sentiment of the feedback. The solution must minimize development effort and provide accurate sentiment scores. Which Azure AI Service should you use for each requirement? 

To analyze the sentiment of text feedback: ___________________________

- [ ] Speech ❌: `This is incorrect because the Speech service is used for processing and recognizing speech, not for analyzing text sentiment.`
- [ ] Face ❌: `This is incorrect because the Face service is used for detecting and recognizing faces, not for analyzing text sentiment.`
- [ ] Text Analytics ✅: `This is correct because the Text Analytics service provides sentiment analysis capabilities to determine the overall sentiment of text feedback.`

To extract key phrases from the text feedback: ___________________________

- [ ] Speech ❌: `This is incorrect because the Speech service is used for processing and recognizing speech, not for extracting key phrases from text.`
- [ ] Text Analytics ✅: `This is correct because the Text Analytics service provides key phrase extraction capabilities to identify important phrases in the text feedback.`
- [ ] Form Recognizer ❌: `This is incorrect because Form Recognizer is used for extracting information from forms and documents, not for extracting key phrases from text.`

To detect the language of the text feedback: ___________________________

- [ ] Custom Vision ❌: `This is incorrect because Custom Vision is used for image classification and object detection, not for detecting the language of text.`
- [ ] Speech ❌: `This is incorrect because the Speech service is used for processing and recognizing speech, not for detecting the language of text.`
- [ ] Text Analytics ✅: `This is correct because the Text Analytics service provides language detection capabilities to identify the language of the text feedback.`

## Q6: Building a Model for an iOS App to Identify Animals

> You are building a model that will be used in an iOS app. You have images of various animals, including cats, dogs, and birds. Each image contains either a cat, a dog, or a bird. You need to use the Custom Vision service to detect which animal is in the image. How should you configure the project in the Custom Vision portal?

**Project Types:** ___________________________

- [ ] Classification ✅: `This is correct because classification is used to categorize images into predefined classes, such as cats, dogs, and birds.`
- [ ] Object Detection ❌: `This is incorrect because object detection is used to identify and locate objects within an image, not to classify the entire image.`

**Classification Types:** ___________________________

- [ ] Multiclass (Single tag per image) ✅: `This is correct because multiclass classification is used when each image contains only one type of animal, such as a cat, dog, or bird.`
- [ ] Multilabel (Multiple tags per image) ❌: `This is incorrect because multilabel classification is used when an image can contain multiple tags, which is not the case here.`

**Domains:** ___________________________

- [ ] Audit ❌: `This is incorrect because the audit domain is not relevant for classifying images of animals.`
- [ ] Food ❌: `This is incorrect because the food domain is not relevant for classifying images of animals.`
- [ ] General ✅: `This is correct because the general domain is suitable for a wide range of image classification tasks, including identifying animals.`
- [ ] General (compact) ✅: `This is correct because the general (compact) domain is optimized for mobile and edge devices, making it suitable for an iOS app.`
- [ ] Landmarks ❌: `This is incorrect because the landmarks domain is used for identifying landmarks, not animals.`
- [ ] Landmarks (compact) ❌: `This is incorrect because the landmarks (compact) domain is used for identifying landmarks, not animals.`
- [ ] Retail ❌: `This is incorrect because the retail domain is used for identifying retail products, not animals.`
- [ ] Retail (compact) ❌: `This is incorrect because the retail (compact) domain is used for identifying retail products, not animals.`

## Q7: Configuring an App for Vision Impaired Users

> You have an app that analyzes images by using the Computer Vision API. You need to configure the app to provide an output for users who are vision impaired. The solution must provide the output in complete sentences. Which API call should you perform?

- [ ] readInStreamAsync ❌: `This is incorrect because readInStreamAsync is used for reading text from images, not for providing descriptive sentences.`
- [ ] tagImageInStreamAsync ❌: `This is incorrect because tagImageInStreamAsync is used for tagging images with keywords, not for providing descriptive sentences.`
- [ ] describeImageInStreamAsync ✅: `This is correct because describeImageInStreamAsync is used to generate a description of the image content in complete sentences, which is suitable for users who are vision impaired.`
- [ ] analyzeImagesByDomainInStreamAsync ❌: `This is incorrect because analyzeImagesByDomainInStreamAsync is used for analyzing images within a specific domain, not for providing descriptive sentences.`

## Q8: Training a Custom Form Recognizer Model

The previous question assumed a universal 50-MB training limit. Supported formats and size limits vary by API version, tier, and model, so the three selected answers are not universally valid. See [Document Intelligence service limits](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/service-limits).

## Q9: Regenerating an API Key

Regenerating `key2` rotates the specified secondary account key, not both keys. The previous request used an incorrect provider path. See the [current Accounts - Regenerate Key REST reference](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/accounts/regenerate-key). Update dependent clients before rotating the other key.

## Q10: Creating a Text Analytics Resource

The historical sample used invalid management SDK names and should not be treated as working code. Create a supported Language resource using the current [Language service quickstart](https://learn.microsoft.com/en-us/azure/ai-services/language-service/sentiment-opinion-mining/quickstart) and validate the selected region and tier.

## Q11: Deploying Text Analytics API Container

The former example used an incorrect container image path. Use the current image and configuration in [Microsoft's sentiment analysis container guide](https://learn.microsoft.com/en-us/azure/ai-services/language-service/sentiment-opinion-mining/how-to/use-containers); it also describes the billing connectivity requirements. Protect credentials.

## Q12: Updating a Computer Vision Resource

The example did not establish that a `properties.features` PATCH enables handwritten-text analysis and should not be used. Consult the actual service API and supported [Image Analysis capabilities](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis).

## Q13: Language Understanding Model

> You've got 4659 chatbots, each with its own Language Understanding model.
> Often, you need to add the same phrases to all the models.
> You need to update the Language Understanding models programmatically to include these phrases.
> How should you complete the code? 
 
```csharp
var result = await client.Features.<value>(
    appId, versionId, new <value>
    {
        EnabledForAllModels = false,
        IsExchangeable = true,
        Name = "PL1",
        Phrases = "item1,item2,item3,item4,item5"
    });
```

Pick the right values for the correct targets. Each value may be used once, more than once, or not at all.

- [ ] **Phraselist** ❌: `This is incorrect because it is not an action. Represents a collection of phrases used in a language understanding model.`
- [ ] **Phrases** ❌: `This is incorrect because it refers to the content, not an action or method. The actual phrases included in the phrase list.`
- [ ] **SavePhraselistAsync** ❌: `This is incorrect because it is not relevant to the code snippet. Saves the phrase list asynchronously to the language understanding model.`
- [ ] **UploadPhraseListAsync** ❌: `This is incorrect because it is not relevant to the code snippet. Uploads a phrase list asynchronously to the language understanding model.`
- [ ]  **PhraseListCreateObject** ✅: `This is correct because it represents an object for creating a phrase list.`
- [ ]  **AddPhraseListAsync** ✅: `This is correct because it adds a phrase list asynchronously.`

```csharp
var result = await client.Features.AddPhraseListAsync(
    appId, versionId, new PhraseListCreateObject 
    {
        EnabledForAllModels = false,
        IsExchangeable = true,
        Name = "PL1",
        Phrases = "item1,item2,item3,item4,item5"
    });
```

## Q14: Building a Multilingual Chatbot with Sentiment Analysis

> You are tasked with building a chatbot that must: <br/>
> - Handle chit-chat, knowledge base queries, and support multiple languages <br/> 
> - Analyze user messages to determine their emotional tone (sentiment analysis) <br/>
> - Automatically choose the most appropriate language model <br/>
> Which services should you integrate into the chatbot?

- [ ] **Translator, Speech, and Dispatch** ❌: `This is incorrect because it does not include chit-chat or knowledge base support.`
- [ ] **QnA Maker, Language Understanding, and Dispatch** ❌: `This is incorrect because it does not include sentiment analysis.` 
- [ ] **Text Analytics, Translator, and Dispatch** ❌: `This is incorrect because it does not include chit-chat or knowledge base support.`
- [ ]  **Language Understanding, Text Analytics, and QnA Maker** ✅: `This is correct because it supports chit-chat, knowledge base, multilingual models, and performs sentiment analysis.`

## Q15: Implementing Image Classification with Custom Vision

> You are developing an application that needs to classify images into different categories. You plan to use Azure Custom Vision to achieve this. Which steps should you follow to create and train a custom image classification model?

- [ ] Create a new Azure SQL Database. ❌: `This is incorrect because creating an Azure SQL Database is not required for setting up a Custom Vision project.`
- [ ] Configure a virtual network. ❌: `This is incorrect because configuring a virtual network is not required for setting up a Custom Vision project.`
- [ ] Create a new Custom Vision project. 1️⃣: `This is correct because creating a new Custom Vision project is the first step in setting up your image classification model.`
- [ ] Upload images and label them. 2️⃣: `This is correct because uploading and labeling images is necessary for training the model with the correct categories.`
- [ ] Train the model. 3️⃣: `This is correct because training the model on the labeled images is essential for it to learn how to classify new images.`
- [ ] Publish the model. 4️⃣: `This is correct because publishing the model makes it available for use in your application.`

## Q16: Exporting a Custom Vision Model for Offline Use

The original question conflated classification and object detection. Export support depends on project type, compact domain and target platform. For a supported existing project, select a compatible compact domain, retrain, and export an eligible iteration; verify the exact target in [export guidance](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/export-your-model). Custom Vision is planned to retire on September 25, 2028.

## Q17: Analyzing Image Using Computer Vision Client Library

The historical code passes a string to a stream method and accesses properties inconsistently, so it is not a working sample. Face detection is not face identification. Consult the supported [Image Analysis SDK documentation](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis) for current examples.

## Q18: Implementing Real-Time Sentiment Analysis in a Customer Feedback System

> You are developing a customer feedback system that needs to analyze text feedback from users in real-time. The system must provide sentiment analysis to determine the overall sentiment of the feedback. Which Azure Cognitive Service should you use, and what method should you call to achieve this?

**Azure Cognitive Service:** ___________________________

- [ ] Translator Text ❌: `This is incorrect because Translator Text is used for translating text between languages, not for sentiment analysis.`
- [ ] Speech to Text ❌: `This is incorrect because Speech to Text converts spoken language into text, not for analyzing the sentiment of text.`
- [ ] Text Analytics ✅: `This is correct because the Text Analytics service provides sentiment analysis capabilities to determine the overall sentiment of the text feedback.`

**Method:** ___________________________

- [ ] TranslateText ❌: `This is incorrect because TranslateText is used for translating text between languages, not for sentiment analysis.`
- [ ] RecognizeOnceAsync ❌: `This is incorrect because RecognizeOnceAsync is used for recognizing speech, not for analyzing the sentiment of text.`
- [ ] AnalyzeSentiment ✅: `This is correct because the AnalyzeSentiment method is used to analyze the sentiment of the input text, determining whether it is positive, negative, or neutral.`

## Q19: Recognizing Employees' Faces Using the Face Recognition API

The former example sent a literal string instead of serialized JSON and its person-group limit claim was not reliable. Face identification is a sensitive, limited-access capability; verify eligibility, supported APIs, consent and legal requirements. See [Face overview](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-identity).
