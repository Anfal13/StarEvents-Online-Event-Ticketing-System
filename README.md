# 🌟 StarEvents - Online Event Ticketing System

<div align="center">

![StarEvents Logo](https://img.shields.io/badge/StarEvents-Premium%20Events-FF6B6B?style=for-the-badge&logo=star&logoColor=white)

**Your premier destination for premium event ticketing in Sri Lanka**

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Entity Framework](https://img.shields.io/badge/Entity%20Framework-Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://docs.microsoft.com/en-us/ef/)

</div>

---

## 🎯 **Overview**

StarEvents is a comprehensive online event ticketing platform designed for Sri Lanka's vibrant event scene. Built with modern web technologies, it provides a seamless experience for event organizers, customers, and administrators to manage events, sell tickets, and track sales.

### ✨ **Key Features**

<table>
<tr>
<td width="50%">

#### 🎪 **For Event Organizers**
- 📅 **Event Management** - Create, edit, and manage events
- 🎫 **Ticket Sales** - Real-time ticket sales tracking
- 📊 **Analytics Dashboard** - Comprehensive sales reports
- 🏷️ **Promotion Codes** - Create and manage discount codes
- 📈 **Revenue Tracking** - Monitor earnings and performance

</td>
<td width="50%">

#### 🎭 **For Customers**
- 🔍 **Event Discovery** - Browse and search events
- 🎫 **Easy Booking** - Streamlined ticket purchasing
- 💳 **Multiple Payment** - Secure payment processing
- 🎁 **Loyalty Points** - Earn and redeem rewards
- 📱 **QR Tickets** - Digital ticket management

</td>
</tr>
</table>

---

## 🚀 **Technology Stack**

<div align="center">

| **Category** | **Technology** | **Version** | **Purpose** |
|:---:|:---:|:---:|:---|
| 🖥️ **Backend** | ASP.NET Core | 8.0 | Web Framework |
| 🗄️ **Database** | Entity Framework Core | 8.0 | ORM |
| 🎨 **Frontend** | Bootstrap 5 | 5.3 | UI Framework |
| 📱 **Icons** | Font Awesome | 6.5.2 | Icon Library |
| 🎨 **Styling** | Custom CSS | - | Custom Design |
| 🔐 **Authentication** | ASP.NET Identity | 8.0 | User Management |
| 📊 **QR Codes** | QRCoder | Latest | QR Generation |

</div>

---

## 🏗️ **System Architecture**

```mermaid
graph TB
    A[👤 Customer] --> B[🌐 Web Application]
    C[🎪 Organizer] --> B
    D[👑 Admin] --> B
    
    B --> E[🎯 Controllers]
    E --> F[🔧 Services]
    F --> G[📊 Repositories]
    G --> H[🗄️ Database]
    
    B --> I[🎨 Views]
    I --> J[📱 Responsive UI]
    
    K[🔐 Authentication] --> B
    L[💳 Payment Processing] --> B
    M[📱 QR Code Generation] --> B
```

---

## 🎭 **User Roles & Permissions**

<div align="center">

| **Role** | **Permissions** | **Access Level** |
|:---:|:---:|:---:|
| 👑 **Admin** | Full system access, user management, global reports | 🔴 **Full** |
| 🎪 **Organizer** | Event management, sales reports, promotions | 🟡 **Limited** |
| 🎭 **Customer** | Event browsing, booking, loyalty points | 🟢 **Basic** |

</div>

---

## 🎨 **Features Showcase**

### 🏠 **Homepage Features**
- 🌟 **Hero Section** - Eye-catching event showcase
- 🎪 **Event Carousel** - Rotating featured events
- 🏷️ **Category Browsing** - Organized event categories
- 🔍 **Search & Filter** - Advanced event discovery

### 🎫 **Event Management**
- 📅 **Event Creation** - Rich event details and images
- 🎨 **Category System** - Organized event classification
- 📊 **Real-time Stats** - Live ticket sales tracking
- 🎯 **Featured Events** - Highlight special events

### 💳 **Booking System**
- 🛒 **Shopping Cart** - Multiple ticket selection
- 💰 **Pricing Tiers** - Flexible ticket pricing
- 🎁 **Promotions** - Discount codes and loyalty points
- 📱 **QR Tickets** - Digital ticket generation

### 📊 **Analytics & Reports**
- 📈 **Sales Dashboard** - Revenue and performance metrics
- 👥 **User Analytics** - Customer behavior insights
- 🎪 **Event Reports** - Detailed event performance
- 📊 **Export Options** - Data export capabilities

---

## 🛠️ **Installation & Setup**

### 📋 **Prerequisites**
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) or [SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [VS Code](https://code.visualstudio.com/)

### 🚀 **Quick Start**

```bash
# 1. Clone the repository
git clone https://github.com/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System.git
cd StarEvents-Online-Event-Ticketing-System

# 2. Navigate to project directory
cd StarEvents-Online-Event-Ticketing-System

# 3. Restore packages
dotnet restore

# 4. Update database connection string in appsettings.json
# 5. Run database migrations
dotnet ef database update

# 6. Build and run the application
dotnet build
dotnet run
```

### ⚙️ **Configuration**

Update `appsettings.json` with your database connection:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=StarEventsDB;Trusted_Connection=true;MultipleActiveResultSets=true"
  }
}
```

---

## 🎯 **Key Features Deep Dive**

### 🎪 **Event Management System**
- **Multi-category Support** - Concerts, Theatre, Cultural Events, Sports, Comedy, Dance
- **Rich Event Details** - Images, descriptions, venue information
- **Date & Time Management** - Flexible scheduling
- **Capacity Management** - Seat availability tracking

### 💳 **Advanced Booking System**
- **Real-time Availability** - Live seat tracking
- **Multiple Payment Methods** - Secure payment processing
- **Promotion System** - Discount codes and loyalty points
- **QR Code Tickets** - Digital ticket generation

### 📊 **Comprehensive Analytics**
- **Sales Reports** - Revenue tracking and analysis
- **User Analytics** - Customer behavior insights
- **Event Performance** - Detailed event metrics
- **Export Capabilities** - Data export in multiple formats

### 🔐 **Security Features**
- **Role-based Access** - Granular permission system
- **Secure Authentication** - ASP.NET Identity integration
- **Data Protection** - Secure data handling
- **Input Validation** - Comprehensive form validation

---

## 🎨 **UI/UX Features**

### 🌟 **Modern Design**
- **Responsive Layout** - Mobile-first design approach
- **Custom Branding** - Professional logo and styling
- **Smooth Animations** - Enhanced user experience
- **Accessibility** - WCAG compliant design

### 🎭 **User Experience**
- **Intuitive Navigation** - Easy-to-use interface
- **Fast Loading** - Optimized performance
- **Real-time Updates** - Live data synchronization
- **Mobile Friendly** - Cross-device compatibility

---

## 📱 **Screenshots**

<div align="center">

| **Homepage** | **Event Details** | **Booking Process** |
|:---:|:---:|:---:|
| 🏠 Modern homepage with event carousel | 🎪 Detailed event information | 💳 Streamlined booking experience |

| **Dashboard** | **Analytics** | **Mobile View** |
|:---:|:---:|:---:|
| 📊 Comprehensive admin dashboard | 📈 Detailed analytics and reports | 📱 Fully responsive mobile design |

</div>

---

## 🔧 **Development**

### 🏗️ **Project Structure**
```
StarEvents-Online-Event-Ticketing-System/
├── Controllers/          # MVC Controllers
├── Models/              # Data Models
├── Services/            # Business Logic
├── Repositories/        # Data Access Layer
├── Views/               # Razor Views
├── wwwroot/             # Static Files
│   ├── css/            # Custom Styles
│   ├── js/             # JavaScript Files
│   └── images/         # Images and Assets
└── Data/               # Database Context
```

### 🧪 **Testing**
```bash
# Run tests
dotnet test

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"
```

---

## 🚀 **Deployment**

### 🌐 **Production Deployment**
1. **Configure Production Database**
2. **Update Connection Strings**
3. **Set Environment Variables**
4. **Deploy to Azure/AWS/On-premise**

### 📊 **Performance Optimization**
- **Database Indexing** - Optimized queries
- **Caching Strategy** - Improved performance
- **CDN Integration** - Fast asset delivery
- **Compression** - Reduced bandwidth usage

---

## 🤝 **Contributing**

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### 🐛 **Bug Reports**
Found a bug? Please [open an issue](https://github.com/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System/issues) with:
- Clear description
- Steps to reproduce
- Expected vs actual behavior

### 💡 **Feature Requests**
Have an idea? We'd love to hear it! Please [open an issue](https://github.com/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System/issues) with:
- Detailed feature description
- Use case scenarios
- Potential implementation ideas

---

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 **Team**

<div align="center">

| **Name** | **Contact** |
|:---:|:---:|
| Umar Arafath | umararafath18@gmail.com |
| Anfal Ahamed | anfalahamed13@gmail.com |
| Umar Fareed | humarfareed@gmail.com |
| Rikaz Rizwan | rikazrizwan1@gmail.com |
| Umair Ahamed | mhdumair2022@gmail.com |


</div>

---

## 📞 **Support**

- 📧 **Email**: support@starevents.com
- 🐛 **Issues**: [GitHub Issues](https://github.com/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System/issues)

---

## 🎉 **Acknowledgments**

- **Bootstrap** - For the amazing UI framework
- **Font Awesome** - For the beautiful icons
- **ASP.NET Core** - For the robust web framework
- **Entity Framework** - For the excellent ORM
- **Community** - For all the support and feedback

---

<div align="center">

### 🌟 **StarEvents - Where Every Event is a Star!** 🌟

[![GitHub stars](https://img.shields.io/github/stars/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System?style=social)](https://github.com/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System)
[![GitHub forks](https://img.shields.io/github/forks/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System?style=social)](https://github.com/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System)
[![GitHub issues](https://img.shields.io/github/issues/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System)](https://github.com/Um4r-Arafath/StarEvents-Online-Event-Ticketing-System/issues)

**Made with ❤️ for the Sri Lankan Event Community**

</div>
