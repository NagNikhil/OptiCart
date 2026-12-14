# OptiCart
Your Intelligent Shopping Companion


OptiCart is primarily designed to eliminate the "Analysis Paralysis" problem that an e-commerce shopper often faces during decision-making about a product. It is believed that this paralysis occurs due to two main reasons:

- Uncertainty regarding the quality of the product under consideration
- Doubts about the fairness of the current price

To address these challenges, OptiCart harnesses the power of machine learning, deep learning, and natural language processing.

## Key Features

### 1. Evaluating Product Quality

To determine the quality of a product, reviews associated with the product are extensively analyzed. However, reviews present their own set of challenges:

- The sheer volume of reviews for each product can be overwhelming
- The presence of fake reviews, which can be categorized into:
  - Computer-generated reviews that mimic genuine feedback
  - Paid reviews intended to artificially boost ratings

OptiCart uses advanced algorithms to sift through the vast number of reviews, identifying genuine feedback while filtering out fake reviews. This helps provide a clearer and more accurate assessment of the product's quality.

### 2. Enhanced Shopping Experience

OptiCart offers customers a more efficient and reliable shopping experience by:

- Eliminating fake computer-generated reviews
- Detecting paid reviews
- Evaluating price fairness
- Recommending genuine products

This saves customers time, reduces decision fatigue, and increases their overall satisfaction with purchases.


## Prerequisites

Before setting up OptiCart, ensure you have:

- **Python** (version 3.10 or higher) installed and added to PATH
- **Node.js and npm** installed and added to PATH
- At least **8GB RAM** (GPU is optional)

## Setup Instructions

Follow these 3 simple steps to set up OptiCart:

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd OptiCart
```

### Step 2: Install Dependencies

Run the setup script to install all required dependencies:

```bash
python setup.py
```

### Step 3: Download Required Models

Download the joblib model file from the link below and place it in the `backend-server` directory:

[Download Model File](https://drive.google.com/drive/u/1/folders/1z2MCfuIaRLS6kblz7E4uj6P-4IXmdHqv)

## Running the Application

Once setup is complete, follow these steps to start OptiCart:

### 1. Start the Backend Server

Open a terminal and run:

```bash
cd backend-server
python app.py
```

The backend server will start running in the background.

### 2. Start the Frontend UI

Open another terminal or command prompt and run:

```bash
cd frontend-UI
npm run dev
```

After a moment, you'll see a message indicating the application is ready with a link to `http://localhost:3000`.

### 3. Access the Application

Navigate to [http://localhost:3000](http://localhost:3000) in your web browser to start using OptiCart.

---

## Project Timeline

Originally built in Dec 2025 – Mar 2026


