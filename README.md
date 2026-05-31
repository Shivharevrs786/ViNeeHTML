# Vinee&Co Real Estate Portal & Partner Dashboard

## Project Overview

Vinee&Co is a React-based real estate portal and channel partner management dashboard designed for property listings across Mumbai, Navi Mumbai, and Thane.

The application provides two primary modules:

1. **Property Portal (Customer Facing)**

   * Browse available properties.
   * Search and filter listings.
   * View detailed property information.
   * Submit property enquiries.

2. **Partner Dashboard (Admin Facing)**

   * Manage property listings.
   * View property statistics.
   * Monitor incoming leads.
   * Add or remove property listings.

---

# Technology Stack

| Component          | Technology                                     |
| ------------------ | ---------------------------------------------- |
| Frontend Framework | React                                          |
| State Management   | React Hooks (useState, useMemo)                |
| Styling            | Inline CSS + Custom CSS                        |
| Fonts              | Google Fonts (Nunito Sans, Cormorant Garamond) |
| Data Source        | Static Mock Data                               |
| Build Tool         | React Environment                              |

---

# Application Features

## 1. Property Portal

### Hero Section

* Premium real estate landing page.
* Search functionality.
* Market statistics display:

  * Active Listings
  * Price Range
  * Localities Covered
  * Partner Rating

### Property Search

Users can search by:

* Property Name
* Location
* Property Type

### Property Filters

#### Property Type

* Apartment
* Flat
* Builder Floor
* Villa
* Bungalow

#### BHK Configuration

* 1 BHK
* 2 BHK
* 3 BHK
* 4 BHK
* 5+ BHK

#### Property Status

* New Launch
* Ready to Move
* Under Construction
* Resale

### Property Cards

Each property card displays:

* Property Image Placeholder
* Status Badge
* Property Type
* Property Name
* Location
* Price
* BHK Configuration
* Area
* Possession Date

Actions:

* View Details
* Enquire

---

## 2. Property Details Modal

Detailed information includes:

### Property Information

* Property Title
* Location
* Price
* Property Type
* Configuration
* Area
* Possession Date
* Builder
* Facing

### Amenities

Example:

* Swimming Pool
* Gym
* Parking
* Concierge
* Garden
* Security

### Quick Actions

* Call Now
* WhatsApp
* Enquire

---

## 3. Enquiry Management

### Enquiry Form

Captures:

* Customer Name
* Phone Number
* Message

### Submission Process

Upon successful submission:

* Confirmation popup displayed.
* Form reset automatically.
* Customer receives acknowledgement message.

---

# Partner Dashboard

## Dashboard Statistics

The dashboard automatically displays:

* Total Listings
* New Launch Listings
* Ready-to-Move Listings
* Under Construction Listings
* Resale Listings
* Total Leads
* Hot Leads

---

## Listing Management

### View Listings

Admin can view:

* Property Name
* Type
* Location
* Price
* Status

### Add New Listing

Required Inputs:

* Property Title
* Location
* Builder
* Area
* Price
* Possession Date
* Property Type
* BHK Configuration
* Status

### Remove Listing

Admin can remove existing listings directly from the dashboard.

---

## Lead Management

### Recent Leads Panel

Displays:

* Customer Name
* Phone Number
* Property Interest
* Budget Range
* Lead Status
* Lead Date

### Lead Categories

| Status | Meaning          |
| ------ | ---------------- |
| Hot    | Immediate Buyer  |
| Warm   | Interested Buyer |
| Cold   | Future Prospect  |

---

# Data Structure

## Property Object

```javascript
{
  id,
  title,
  type,
  bhk,
  location,
  area,
  price,
  priceDisplay,
  status,
  possession,
  builder,
  amenities,
  facing
}
```

## Lead Object

```javascript
{
  id,
  name,
  phone,
  interest,
  budget,
  status,
  date
}
```

---

# User Workflow

## Customer Journey

1. Open Property Portal.
2. Search properties.
3. Apply filters.
4. View property details.
5. Submit enquiry.
6. Await sales team contact.

## Admin Journey

1. Open Partner Dashboard.
2. Review listing statistics.
3. Add new property listings.
4. Remove outdated listings.
5. Monitor incoming leads.

---

# Current Limitations

1. Property images are represented using gradient placeholders.
2. Data is stored in frontend memory only.
3. No backend database integration.
4. No user authentication.
5. No CRM integration.
6. No API connectivity.
7. Lead data is static and not persisted.

---

# Recommended Future Enhancements

## Phase 2

### Property Management

* Upload property images.
* Multiple image galleries.
* Video walkthrough support.

### Lead Management

* Lead database integration.
* CRM integration.
* Auto lead assignment.

### Communication

* WhatsApp API integration.
* Email notifications.
* SMS alerts.

### User Features

* User registration and login.
* Favourite properties.
* Saved searches.
* Property comparison.

### Admin Features

* Role-based access control.
* Analytics dashboard.
* Sales conversion tracking.
* Report generation.

### Infrastructure

* Backend API development.
* Database integration (MongoDB/MySQL/PostgreSQL).
* Cloud deployment.
* Security implementation.

---

# Project Coverage

### Locations

* Mumbai
* Navi Mumbai
* Thane

### Property Categories

* Apartments
* Flats
* Builder Floors
* Villas
* Bungalows

### Business Type

Real Estate Channel Partner & Property Brokerage Portal

---

# Version Information

Version: 1.0

Status: Functional Frontend Prototype

Prepared For: Vinee&Co Real Estate Services

Prepared By: Development Team
