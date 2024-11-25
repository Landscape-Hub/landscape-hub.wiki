Detailed definition of the `Agent` entity in C#, including its attributes, data annotations, and relationships with other entities in your system. This will help you understand how agents interact within your landscape business application.

---

## **Agent Entity Definition**

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ScorecardAPI.Entities
{
    public class Agent
    {
        [Key]
        public int AgentID { get; set; }

        // **Business Information**
        [Required]
        [StringLength(255)]
        public string CompanyName { get; set; }

        [Required]
        [StringLength(255)]
        public string ContactPersonFirstName { get; set; }

        [Required]
        [StringLength(255)]
        public string ContactPersonLastName { get; set; }

        [Required]
        [EmailAddress]
        [StringLength(255)]
        public string Email { get; set; }

        [Required]
        [Phone]
        [StringLength(20)]
        public string PhoneNumber { get; set; }

        // **Business Address**
        [Required]
        [StringLength(255)]
        public string BusinessStreetAddress { get; set; }

        [Required]
        [StringLength(100)]
        public string BusinessCity { get; set; }

        [Required]
        [StringLength(100)]
        public string BusinessStateOrProvince { get; set; }

        [Required]
        [StringLength(20)]
        public string BusinessPostalCode { get; set; }

        [Required]
        [StringLength(100)]
        public string BusinessCountry { get; set; }

        [Url]
        [StringLength(255)]
        public string WebsiteUrl { get; set; }

        // **Profile Information**
        [Required]
        [StringLength(1000)]
        public string Bio { get; set; }

        [Required]
        public string ServicesOffered { get; set; } // JSON or comma-separated list

        public string LicensesAndCertifications { get; set; } // JSON or list

        [StringLength(255)]
        public string ProfilePictureUrl { get; set; }

        // **Subscription Information**
        [Required]
        [StringLength(100)]
        public string SubscriptionPlan { get; set; } // e.g., Basic, Premium

        public DateTime? SubscriptionExpiryDate { get; set; }

        // **Ratings**
        public double? AverageRating { get; set; }
        public int? TotalReviews { get; set; }

        // **Availability**
        [StringLength(500)]
        public string WorkingHours { get; set; } // e.g., "Mon-Fri 9am-5pm"

        [StringLength(500)]
        public string AvailableDates { get; set; } // Could be JSON or other format

        [StringLength(500)]
        public string ServiceAreas { get; set; } // Comma-separated list

        // **Account Information**
        public DateTime CreatedDate { get; set; }
        public DateTime LastUpdatedDate { get; set; }

        // **Navigation Properties**
        public ICollection<Service> Services { get; set; }
        public ICollection<PortfolioItem> PortfolioItems { get; set; }
        public ICollection<Inquiry> Inquiries { get; set; }
        public ICollection<Review> Reviews { get; set; }
        public ICollection<Project> Projects { get; set; }

        // **Communication Preferences**
        public bool EmailNotificationsEnabled { get; set; }
        public bool SMSNotificationsEnabled { get; set; }
    }
}
```

---

## **Explanation of Agent Entity Fields**

### **Business Information**

- **AgentID**: Primary key for the agent.
- **CompanyName**: The name of the agent's company or business.
- **ContactPersonFirstName** and **ContactPersonLastName**: Names of the primary contact person.
- **Email**: Agent's email address for communication and login.
- **PhoneNumber**: Contact phone number.

### **Business Address**

- **BusinessStreetAddress**, **BusinessCity**, **BusinessStateOrProvince**, **BusinessPostalCode**, **BusinessCountry**: Complete business address details.
- **WebsiteUrl**: Agent's business website URL.

### **Profile Information**

- **Bio**: Description of the agent's business and expertise.
- **ServicesOffered**: List of services provided (stored as JSON or comma-separated string).
- **LicensesAndCertifications**: Professional licenses or certifications (could be a JSON string).
- **ProfilePictureUrl**: URL to the agent's profile picture.

### **Subscription Information**

- **SubscriptionPlan**: Current subscription tier (e.g., Basic, Premium).
- **SubscriptionExpiryDate**: Date when the subscription expires.

### **Ratings**

- **AverageRating**: Average rating from client reviews.
- **TotalReviews**: Total number of reviews received.

### **Availability**

- **WorkingHours**: Typical working hours (e.g., "Mon-Fri 9am-5pm").
- **AvailableDates**: Specific dates or date ranges when the agent is available.
- **ServiceAreas**: Geographic areas where services are offered.

### **Account Information**

- **CreatedDate**: Account creation date.
- **LastUpdatedDate**: Date when the account was last updated.

### **Communication Preferences**

- **EmailNotificationsEnabled**: Indicates if email notifications are enabled.
- **SMSNotificationsEnabled**: Indicates if SMS notifications are enabled.

### **Navigation Properties**

- **Services**: Collection of services offered by the agent.
- **PortfolioItems**: Collection of portfolio items showcasing past work.
- **Inquiries**: Collection of client inquiries received.
- **Reviews**: Collection of reviews from clients.
- **Projects**: Collection of projects the agent is involved in.

---

## **Relationships with Other Entities**

### **1. Services**

- **Type**: One-to-Many
- **Details**: An agent can offer multiple services.
- **Implementation**:
  - **Agent Entity**: `public ICollection<Service> Services { get; set; }`
  - **Service Entity**:
    ```csharp
    public int AgentID { get; set; }
    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    ```

### **2. PortfolioItems**

- **Type**: One-to-Many
- **Details**: An agent can have multiple portfolio items.
- **Implementation**:
  - **Agent Entity**: `public ICollection<PortfolioItem> PortfolioItems { get; set; }`
  - **PortfolioItem Entity**:
    ```csharp
    public int AgentID { get; set; }
    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    ```

### **3. Inquiries**

- **Type**: One-to-Many
- **Details**: An agent can receive multiple inquiries from clients.
- **Implementation**:
  - **Agent Entity**: `public ICollection<Inquiry> Inquiries { get; set; }`
  - **Inquiry Entity**:
    ```csharp
    public int AgentID { get; set; }
    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    ```

### **4. Reviews**

- **Type**: One-to-Many
- **Details**: An agent can receive multiple reviews.
- **Implementation**:
  - **Agent Entity**: `public ICollection<Review> Reviews { get; set; }`
  - **Review Entity**:
    ```csharp
    public int AgentID { get; set; }
    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    ```

### **5. Projects**

- **Type**: One-to-Many
- **Details**: An agent can work on multiple projects.
- **Implementation**:
  - **Agent Entity**: `public ICollection<Project> Projects { get; set; }`
  - **Project Entity**:
    ```csharp
    public int AgentID { get; set; }
    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    ```

---

## **Associated Entities**

### **Service Entity**

Represents the services offered by the agent.

```csharp
public class Service
{
    [Key]
    public int ServiceID { get; set; }

    [Required]
    public int AgentID { get; set; }

    [Required]
    [StringLength(255)]
    public string ServiceName { get; set; }

    public string Description { get; set; }

    // Additional properties...

    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
}
```

### **PortfolioItem Entity**

Represents the agent's past projects or work samples.

```csharp
public class PortfolioItem
{
    [Key]
    public int PortfolioItemID { get; set; }

    [Required]
    public int AgentID { get; set; }

    [Required]
    [StringLength(255)]
    public string Title { get; set; }

    public string Description { get; set; }

    // Additional properties...

    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
}
```

### **Inquiry Entity**

Represents client inquiries directed to the agent.

```csharp
public class Inquiry
{
    [Key]
    public int InquiryID { get; set; }

    [Required]
    public int ClientID { get; set; }

    [Required]
    public int AgentID { get; set; }

    // Additional properties...

    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    [ForeignKey("ClientID")]
    public Client Client { get; set; }
}
```

### **Review Entity**

Represents reviews left by clients for the agent.

```csharp
public class Review
{
    [Key]
    public int ReviewID { get; set; }

    [Required]
    public int AgentID { get; set; }

    [Required]
    public int ClientID { get; set; }

    // Additional properties...

    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    [ForeignKey("ClientID")]
    public Client Client { get; set; }
}
```

### **Project Entity**

Represents projects that the agent is working on or has completed.

```csharp
public class Project
{
    [Key]
    public int ProjectID { get; set; }

    [Required]
    public int AgentID { get; set; }

    [Required]
    public int ClientID { get; set; }

    // Additional properties...

    [ForeignKey("AgentID")]
    public Agent Agent { get; set; }
    [ForeignKey("ClientID")]
    public Client Client { get; set; }
}
```

---

## **Entity Relationship Diagram (Simplified)**

```
Agent
  ├── Services (One-to-Many)
  ├── PortfolioItems (One-to-Many)
  ├── Inquiries (One-to-Many)
  ├── Reviews (One-to-Many)
  └── Projects (One-to-Many)
```

---

## **Implementing Relationships**

When using Entity Framework Core, these relationships can be configured using the Fluent API in the `OnModelCreating` method:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Agent to Services
    modelBuilder.Entity<Agent>()
        .HasMany(a => a.Services)
        .WithOne(s => s.Agent)
        .HasForeignKey(s => s.AgentID);

    // Agent to PortfolioItems
    modelBuilder.Entity<Agent>()
        .HasMany(a => a.PortfolioItems)
        .WithOne(p => p.Agent)
        .HasForeignKey(p => p.AgentID);

    // Agent to Inquiries
    modelBuilder.Entity<Agent>()
        .HasMany(a => a.Inquiries)
        .WithOne(i => i.Agent)
        .HasForeignKey(i => i.AgentID);

    // Agent to Reviews
    modelBuilder.Entity<Agent>()
        .HasMany(a => a.Reviews)
        .WithOne(r => r.Agent)
        .HasForeignKey(r => r.AgentID);

    // Agent to Projects
    modelBuilder.Entity<Agent>()
        .HasMany(a => a.Projects)
        .WithOne(p => p.Agent)
        .HasForeignKey(p => p.AgentID);

    // Additional configurations...
}
```

---

## **Summary**

- The **Agent** entity represents service providers in your landscape business application.
- It includes detailed information about the agent's business, services, availability, and contact details.
- The **Agent** entity has one-to-many relationships with several other entities:
  - **Services**: Services offered by the agent.
  - **PortfolioItems**: Past projects or work samples.
  - **Inquiries**: Client inquiries received.
  - **Reviews**: Feedback from clients.
  - **Projects**: Landscaping projects the agent is involved in.
- These relationships enable comprehensive management of agents and their interactions within the system.

---

## **Next Steps**

- **Integrate Entities**: Incorporate these entities into your application's data model.
- **Database Migration**: Use Entity Framework Core migrations to update your database schema.
- **Business Logic Implementation**: Implement the necessary business logic to handle operations like creating services, managing inquiries, and processing reviews.
- **Testing**: Thoroughly test the relationships and data integrity across entities.

---

Feel free to ask if you need further clarification or assistance with specific aspects of these entities or their implementation!