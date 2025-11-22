# Public Transport API

מערכת API לניהול קווי תחבורה ציבורית.
המערכת כוללת שלוש ישויות:
- Bus
- Driver
- Route

---

## מבנה פרויקט

Entities:
- Bus
- Driver
- Route

Controllers:
- BusesController
- DriversController
- RoutesController

---

## Endpoints

### Bus
GET     api/buses  
GET     api/buses/{id}  
POST    api/buses  
PUT     api/buses/{id}  
DELETE  api/buses/{id}  

### Driver
GET     api/drivers  
GET     api/drivers/{id}  
POST    api/drivers  
PUT     api/drivers/{id}  
DELETE  api/drivers/{id}  

### Route
GET     api/routes  
GET     api/routes/{id}  
POST    api/routes  
PUT     api/routes/{id}  
DELETE  api/routes/{id}  
