```mermaid
erDiagram

    "CounterpartyQueueItem" {
        long ID PK "Identifier"
        int Retries
        enum ProcessingStatus
        datetime LastUpdate
        long CounterpartyId
    }

    "FilePath" {
        long ID PK "Identifier"
        text Path
    }

    "IntegrationRule" {
        long ID PK "Identifier"
        text Name
        data XmlRule
    }

    "AccessRightsRule" {
        long ID PK "Identifier"
    }

    "AccessRightsRuleBusinessUnits" {
        long ID PK "Identifier"
        long AccessRightsRuleId FK "Reference to AccessRightsRule.ID"
    }

    "AccessRightsRuleDepartments" {
        long ID PK "Identifier"
        long AccessRightsRuleId FK "Reference to AccessRightsRule.ID"
    }

    "AccessRightsRuleDocumentGroups" {
        long ID PK "Identifier"
        long AccessRightsRuleId FK "Reference to AccessRightsRule.ID"
    }

    "AccessRightsRuleDocumentKinds" {
        long ID PK "Identifier"
        long AccessRightsRuleId FK "Reference to AccessRightsRule.ID"
    }

    "AccessRightsRuleMembers" {
        long ID PK "Identifier"
        long AccessRightsRuleId FK "Reference to AccessRightsRule.ID"
    }

    "Company" {
        long ID PK "Identifier"
        enum CategoryDEVRX
    }

    "CompanyExchangeBoxes" {
        long ID PK "Identifier"
        long CounterpartyId FK "Reference to Company.ID"
    }

    "CompanyBase" {
        long ID PK "Identifier"
    }

    "CompanyBaseExchangeBoxes" {
        long ID PK "Identifier"
        long CounterpartyId FK "Reference to CompanyBase.ID"
    }

    "Counterparty" {
        long ID PK "Identifier"
    }

    "CounterpartyExchangeBoxes" {
        long ID PK "Identifier"
        long CounterpartyId FK "Reference to Counterparty.ID"
    }

    "Currency" {
        long ID PK "Identifier"
    }

    "CurrencyExchangeRateDEVRX" {
        long ID PK "Identifier"
        long CurrencyId FK "Reference to Currency.ID"
        text AlphaCode
        text Value
        datetime Date
    }

    "Department" {
        long ID PK "Identifier"
    }

    "DepartmentRecipientLinks" {
        long ID PK "Identifier"
        long MemberId FK "Reference to Member.ID"
        text Sid
        long GroupId FK "Reference to Department.ID"
    }

    "Meeting" {
        long ID PK "Identifier"
    }

    "MeetingMembers" {
        long ID PK "Identifier"
        long MeetingId FK "Reference to Meeting.ID"
    }

    "OfficialDocument" {
        long ID PK "Identifier"
    }

    "OfficialDocumentTracking" {
        long ID PK "Identifier"
        long OfficialDocumentId FK "Reference to OfficialDocument.ID"
    }

    "OfficialDocumentVersions" {
        long ID PK "Identifier"
        long ElectronicDocumentId FK "Reference to OfficialDocument.ID"
    }

    "Person" {
        long ID PK "Identifier"
    }

    "PersonExchangeBoxes" {
        long ID PK "Identifier"
        long CounterpartyId FK "Reference to Person.ID"
    }

    "Project" {
        long ID PK "Identifier"
    }

    "ProjectClassifier" {
        long ID PK "Identifier"
        long ProjectCoreId FK "Reference to Project.ID"
    }

    "ProjectTeamMembers" {
        long ID PK "Identifier"
        long ProjectCoreId FK "Reference to Project.ID"
    }

    "AccessRightsRuleReport" {
    }

    "DocsStatistics" {
    }

    "UniversalTransferDocument" {
        long ID PK "Identifier"
    }

    "UniversalTransferDocumentTracking" {
        long ID PK "Identifier"
        long OfficialDocumentId FK "Reference to UniversalTransferDocument.ID"
    }

    "UniversalTransferDocumentVersions" {
        long ID PK "Identifier"
        long ElectronicDocumentId FK "Reference to UniversalTransferDocument.ID"
    }

    "ConstantsGroup" {
        long ID PK "Identifier"
        text Name
        text Guid
        bool IsSystem
        text Description
    }

    "ConstantsSetting" {
        long ID PK "Identifier"
        text Name
        text Value
        bool IsSystem
        enum Type
        text StringValue
        text DoubleValue
        datetime DateValue
        text PasswordValue
        text PasswordTemp
        text PublicValue
        bool BoolValue
        text Guid
        text Description
        long IdentifierValue
        int IntegerValue
        long ConstantsGroupId FK "Reference to ConstantsGroup.ID"
    }

    "AccessRightsRuleBusinessUnits" }o--|| "AccessRightsRule" : "AccessRightsRule"
    "AccessRightsRuleDepartments" }o--|| "AccessRightsRule" : "AccessRightsRule"
    "AccessRightsRuleDocumentGroups" }o--|| "AccessRightsRule" : "AccessRightsRule"
    "AccessRightsRuleDocumentKinds" }o--|| "AccessRightsRule" : "AccessRightsRule"
    "AccessRightsRuleMembers" }o--|| "AccessRightsRule" : "AccessRightsRule"
    "CompanyExchangeBoxes" }o--|| "Company" : "Counterparty"
    "CompanyBaseExchangeBoxes" }o--|| "CompanyBase" : "Counterparty"
    "CounterpartyExchangeBoxes" }o--|| "Counterparty" : "Counterparty"
    "CurrencyExchangeRateDEVRX" }o--|| "Currency" : "Currency"
    "DepartmentRecipientLinks" }o--|| "Department" : "Group"
    "MeetingMembers" }o--|| "Meeting" : "Meeting"
    "OfficialDocumentTracking" }o--|| "OfficialDocument" : "OfficialDocument"
    "OfficialDocumentVersions" }o--|| "OfficialDocument" : "ElectronicDocument"
    "PersonExchangeBoxes" }o--|| "Person" : "Counterparty"
    "ProjectClassifier" }o--|| "Project" : "ProjectCore"
    "ProjectTeamMembers" }o--|| "Project" : "ProjectCore"
    "UniversalTransferDocumentTracking" }o--|| "UniversalTransferDocument" : "OfficialDocument"
    "UniversalTransferDocumentVersions" }o--|| "UniversalTransferDocument" : "ElectronicDocument"
    "ConstantsSetting" }o--|| "ConstantsGroup" : "ConstantsGroup"
```
