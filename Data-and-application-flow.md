## Components

### Web App (or Backendless)
- Add Users masterlist with Active flag
- Add Shelter masterlist with default attributes [Name, Location, Contact Number, Contact person, VerifiedOn]. Verified flag should be True (or have a VerifiedOn DateTime column that can be used instead of a flag).
- Add Disaster with key details [Name, Date, Status, Impacted Location(s), Assessment Location(s)]. Status drives the sync decision.
- Edit + Delete Assessments. Cannot Add new (?)
- CRUD on Attributes (Key-value pairs) that can be shared between Shelters and Assessments
- Ability to have a detailed view of a Disaster incident (with associated Assessments and Shelter data)

### Mobile App
- Sync on start. 
    - Check connectivity. Below steps only if connection is available.
    - Prompt for UserId. 
    - Pull down Disaster and Shelter data. 
    - Upload Shelter (if new added) and Assessment. 
    - Shelter data updated as a part of Assessment should not affect the Shelter master. 
    - Remove Assessments for which Disasters are inactive.
    - The filename should have a datetime component indicating the Sync time.
  Questions/Future points:
    - Uniquely identify an Assessment such that it can be merged 
    - Stale view of assessment data locally (unless only one person covers a Disaster location)

- Home page:
    - Sync button on top right corner
    - List active disasters
    - Click on a disaster should take to "Assessments" for that disaster. 

- Add/Edit Assessment:
    - Saved locally
    - Name and Location are key properties.
    - Has a set of Attributes to choose from.
    - Has a set of Shelters for the assessment location. 
          - Driven from the Shelter masterlist pulled as part of sync with default attribute values. 
          - Can edit the default values.
          - Cannot add new Attributes.
          - Can Add new Shelter (Unverified. VerifiedOn = DateTime.MaxValue).
    - Associate the date with Assessment on local Save.


## Flow
    - Admin to setup Users (Web)
    - Admin to Add/Edit list of Shelters before incident (Web)
    - Admin to Add/Edit Disaster Incident (Web)
    - Staff with mobile syncs data before going on field (Mobile)
    - Staff selects disaster if available (Mobile)
    - Staff links shelter to a disaster. Can edit default values and can suggest new shelters (Mobile)
    - Staff provides assessment details for disaster (Mobile)
    - Staff returns within network coverage and is able to sync data (Mobile)
    - Admin gets an email indicating new data available (Email - Backendless)
    - Admin able to pull CSV reports for disaster (Web)