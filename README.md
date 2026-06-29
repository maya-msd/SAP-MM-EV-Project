# SAP-MM-EV-Project
A project to showcase SAP MM and ABAP integration
# SAP S/4HANA MM & ABAP Integration: Lean Procurement System for EV Startup

## 📌 Project Overview
This project demonstrates an end-to-end implementation of an agile, automated procurement system for **VoltDrive Motors**, a fictional electric vehicle startup based in Vadodara. The goal was to eliminate administrative waste, prevent warehouse overcrowding, and automate vendor assignment during the Purchase Requisition (PR) stage.

### 🌟 Key Highlights:
- **Full MM Configuration:** Built enterprise structure and master data tailored for a suburban manufacturing hub.
- **Custom ABAP Enhancement:** Implemented a S/4HANA BAdI to inject a dual-validation "Quantity Sanity Check" prior to PR creation.
- **Business Operations Impact:** Reduced PR processing delays by eliminating manual quantity verification steps.

---

## 🏢 1. Functional Architecture & MM Configuration

### Enterprise Structure
- **Company Code:** `V001` (VoltDrive India Pvt. Ltd.)
- **Plant:** `VAD1` (Vadodara Assembly Plant - Outskirts Hub)
- **Purchasing Organization:** `VCP1` (Centralized Purchasing team for bulk negotiation)
- **Storage Locations (SLocs):**
  - `RM01` (Raw Materials Warehouse - Batteries/Chassis)
  - `WIP1` (Work-in-Progress Assembly Line)
  - `FG01` (Finished Goods Yard - Completed Scooters)
  - `SP01` (Spare Parts & Aftermarket Service)

### Master Data Design
- **ROH (Raw Materials):** Managed by both quantity and value (e.g., Lithium-ion battery packs).
- **ERT (Spare Parts):** Tracked by quantity for fast-paced assembly line maintenance.

---

## 💻 2. Technical Architecture & ABAP Enhancement

### The Problem:
In a fast-growing startup, manual changes to PR quantities cause supply chain delays or inventory overflows. Standard SAP allows any quantity to be requested without checking current factory demand or physical warehouse limits.

### The Solution:
Implemented BAdI `ME_PROCESS_REQ_C` (Method: `PROCESS_ITEM`) to run an automated check the moment a user attempts to save a PR.

### Validation Logic:
1. **Production Target Check:** Queries custom table `ZPROD_PLAN`. If the requested material quantity exceeds 120% of the weekly production forecast, the PR is flagged.
2. **Storage Capacity Check:** Queries table `MARD` and custom table `ZCAPACITY`. If the incoming volume exceeds the maximum threshold for Storage Location `RM01`, an error message is thrown.

```abap
" Snippet of the validation check inside the BAdI
METHOD if_ex_me_process_req_cust~process_item.
  DATA: ls_item TYPE mereq_item.
  ls_item = im_item->get_data( ).

  " 1. Fetch capacity limits from custom Z-table
  SELECT SINGLE max_cap FROM zcapacity INTO lv_max_cap 
    WHERE lgort = ls_item-lgort AND matnr = ls_item-matnr.

  " 2. Trigger validation
  IF ( ls_item-menge + lv_current_stock ) > lv_max_cap.
    " Raise SAP standard error message to block saving
    macro_force_error_message.
  ENDIF.
ENDMETHOD.
