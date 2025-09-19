---

# **Digital Twin-Based Crowd Management System**

Welcome to the **Digital Twin-based Crowd Management System** repository! This project uses **Digital Twin** technology combined with **mobile network data** to enhance crowd safety and manage crowd dynamics in real-time at large-scale events like Kumbh Mela, political rallies, and more.

---

## **Problem Overview**

Mega-events, such as religious festivals or political rallies, can attract huge crowds, posing risks like stampedes, congestion, and surges. Current crowd management systems are often **reactive** — they detect overcrowding only after it occurs. What’s needed is a **proactive** system that can predict and mitigate risks before they reach critical levels.

---

## **Our Solution**

We’ve developed a **Digital Twin-based Crowd Management System** that provides real-time insights and predictive alerts to authorities based on crowd density, leveraging **mobile network data**. A **Digital Twin** is a virtual, real-time replica of the event site, allowing authorities to anticipate overcrowding and take action before situations escalate.

---

## **Key Features**

* **Real-time Crowd Density Mapping**: Using mobile network data (device counts per cell tower), we estimate crowd levels in different zones.
* **Predictive Digital Twin Engine**: Simulates crowd density and predicts risk levels (Safe, Warning, Critical).
* **Alert System**: Authorities receive proactive alerts on a mobile app when crowd density exceeds safe thresholds.
* **Simulation Module**: Includes a test simulator to generate fake crowd data for demonstrations.
* **Scalable Design**: Can integrate CCTV, IoT, and even drone feeds in the future.

---

## **Technologies Used**

* **Frontend**: React.js (using Create React App)
* **Backend**: Node.js, Express.js, Socket.IO (for real-time communication)
* **Mobile Data Source**: Mobile tower density (to be integrated with real-world data sources)
* **Crowd Detection**: Python YOLO model for real-time crowd detection
* **Simulator**: Custom random data generator for crowd simulation
* **Authority App**: Alerts API for mobile app integration (future implementation)

---

## **Getting Started**

### **1. Setting up the Backend (Python YOLO Model)**

1. **Navigate to the `backend` folder**:

   ```bash
   cd backend
   ```

2. **Set up the Python environment**:

   * If you don't have `virtualenv` installed, you can install it with:

     ```bash
     pip install virtualenv
     ```

   * Create and activate the virtual environment:

     ```bash
     virtualenv venv
     source venv/bin/activate  # On Windows use `venv\Scripts\activate`
     ```

3. **Install the required dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Start the backend server**:
   To start the backend server, run:

   ```bash
   python start_server.py
   ```

   The server will initialize the **YOLO model** for crowd detection and will be ready to receive crowd data for processing.

---

### **2. Setting up the Frontend (React App)**

1. **Navigate to the root of the repository** and install Node.js dependencies:

   ```bash
   npm install
   ```

2. **Start the frontend app** in development mode:

   ```bash
   npm start
   ```

   This will start the React app on **[http://localhost:3000](http://localhost:3000)**. The page will reload automatically when you make changes.

---

### **3. Building the React App for Production**

To optimize and prepare your React app for production, use the following command to create a **production build**. This bundles the app, minifies the code, and optimizes it for better performance.

1. **Run the build command**:

   ```bash
   npm run build
   ```

   This will create a **`build/`** folder containing the production-ready assets. You can then deploy these files to your preferred hosting service (e.g., Netlify, Vercel, AWS, etc.).

---

### **4. Test the System**

After starting both the backend (Python server) and frontend (React app), the system will begin processing real-time crowd data and updating the Digital Twin model. You can test the crowd simulation and alert system by triggering different crowd densities in the frontend interface.

---

## **How to Use the Alert System**

* **Alerts API**: The backend exposes an API for alert management. Authorities can use the API to receive crowd density alerts based on the current zone's occupancy.
* **Sample Alert**: For example, if **Zone-3** reaches 92% capacity, the system will issue a **CRITICAL** alert and advise action, such as "Deploy police diversion."

---

## **Get the Large Data Files**

You can download large files related to this project (e.g., data files, models) from the **[Releases Section](https://github.com/yourusername/repository-name/releases)** of this repository.

---

## **Use Cases**

This system is ideal for:

* **Religious gatherings** like Kumbh Mela
* **Political rallies** and large stadium events
* **Disaster evacuation** planning (e.g., floods, earthquakes)

---

## **Why This Is Innovative**

* **Proactive Crowd Management**: Our system uses **predictive analytics** to prevent overcrowding, rather than simply detecting it after it happens.
* **Mobile Network-Based**: We utilize **mobile network data**, which is ubiquitous and cost-effective, especially for rural or remote locations.
* **Scalable Architecture**: The system can easily integrate additional technologies, such as **CCTV**, **IoT sensors**, or **drones**, in the future.

---

## **Working of the Project**

Here’s a visual guide to help you understand the functioning of the **Digital Twin-based Crowd Management System**.

### **1. Real-Time Data Ingestion**

* Mobile network data (device counts per cell tower) is used to estimate crowd density in each zone.
* ![WhatsApp Image 2025-09-19 at 07 14 12](https://github.com/user-attachments/assets/d3ec2643-6d3d-4957-92e6-ea40f76397a2)


### **2. Digital Twin Visualization**

* The **Digital Twin** continuously updates, showing current crowd density in each zone.



https://github.com/user-attachments/assets/003f4053-a5aa-48fa-9b79-b3c18b7987cb





### **3. Risk Prediction and Alert System**

* As the crowd density reaches dangerous levels, the system predicts risks and sends real-time alerts to authorities.
![WhatsApp Image 2025-09-19 at 07 14 11](https://github.com/user-attachments/assets/9ca4f14a-760b-473d-9c4e-5b46ce23c2c5)


### **4. Crowd Detection Using YOLO Model**

* The backend uses the **YOLO model** to detect crowd congestion and generate alerts when necessary. 

---

## **Tagline**

"We build a Digital Twin of the crowd, so authorities can stay one step ahead of disasters."

---
