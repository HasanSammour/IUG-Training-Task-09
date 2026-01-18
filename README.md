<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Task Solution 

# 🔍 Task 09 – Products Listing Pro

## 📋 Project Overview
Enhanced the Products Index page with **advanced filtering, searching, and sorting capabilities**. Transformed the basic products listing into a **production-ready management interface** with real-time filtering and query persistence.

---

## ✨ Key Features

### 🔎 **Advanced Search**
- ✅ **Name & Description Search** – Instant filtering as you type
- ✅ **Real-time Results** – Updates immediately with search terms
- ✅ **Combined Filtering** – Works with category/supplier filters

### 🎛️ **Smart Filters**
- ✅ **Category Filter** – Dropdown with product counts
- ✅ **Supplier Filter** – Dropdown with engagement stats
- ✅ **Combinable Filters** – Search + Category + Supplier together
- ✅ **Active Filter Badges** – Visual feedback for applied filters

### 📊 **Multiple Sorting**
- ✅ **6 Sorting Options** – Newest, Oldest, Price (High/Low), Name (A/Z)
- ✅ **Visual Indicators** – Icons show current sort method
- ✅ **Whitelist Protected** – Only allowed sort fields accepted

### 🔗 **Query Persistence**
- ✅ **Filter Persistence** – Maintains selections across pagination
- ✅ **withQueryString()** – Laravel's built-in query preservation
- ✅ **Reset Functionality** – One-click clear all filters

### 🎨 **Professional UI**
- ✅ **Filter Toolbar** – Dedicated section above products table
- ✅ **Active Filter Badges** – Click to remove individual filters
- ✅ **Statistics Updates** – Counts reflect current filters
- ✅ **Empty State** – Clear message when no products match

---

## 🛠️ Technologies Enhanced

- **Laravel 12** – Blade templating with layout inheritance
- **Bootstrap 5** – Grid system for responsive layout
- **CSS3** – Custom styling for active states and animations
- **JavaScript** – Dynamic navbar and alert handling
- **FontAwesome** – Consistent icon usage

---

## 🗂️ Project Structure Updates

```
app/
├── Http/
│   ├── Controllers/
│   │   └── ProductController.php         # UPDATED: Update index function to handle searching and filtering
│ 
├── Models/                               # No changes
└── Providers/                            # No changes

database/
├── seeders/                              # UPDATED: To ensure that admin have No products
├── factories/                            # UPDATED: To ensure that admin have No products
└── migrations/                           # No new migrations

resources/views/
├── products/
│   └── index.blade.php                   # UPDATED: Add new searching/filtering section & Update pagination
└── welcome.blade.php                     # UPDATED: New version for Task 09

```

---

## 🚀 Installation & Setup

```bash
# 1. Clone and navigate to project
git clone https://github.com/HasanSammour/IUG-Training-Task-09.git
cd IUG-Training-Task-09

# 2. Install dependencies
composer install

# 3. Setup environment
cp .env.example .env
php artisan key:generate

# 4. Configure database (update .env)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=task09
DB_USERNAME=root
DB_PASSWORD=

# 5. Run migrations (in correct order)
php artisan migrate

# 6. Seed the database
php artisan db:seed

# 7. Start development server
php artisan serve

```

---

## 📱 User Experience

### **For Regular Users:**
- See only their products
- Advanced filtering within their collection
- Real-time statistics updates
- Intuitive filter management

### **For Admin Users:**
- View all system products
- Advanced filtering across all data
- Owner column in listings
- Complete system oversight

### **Key Interactions:**
1. **Type in search** → Instant filtering
2. **Select category** → Narrow results
3. **Choose supplier** → Further refinement
4. **Change sort** → Reorder products
5. **Click pagination** → Filters persist
6. **Click reset** → Clear all filters

---

## 🔗 Related Tasks

| Task | Description | Repository |
|------|-------------|------------|
| **Task 03 – Part 1** | Basic Database Operations | [![GitHub](https://img.shields.io/badge/GitHub-Task_03_Part_1-blue)](https://github.com/HasanSammour/IUG-Training-Task-03) |
| **Task 03 – Part 2** | Product CRUD Operations | [![GitHub](https://img.shields.io/badge/GitHub-Task_03_Part_2-blue)](https://github.com/HasanSammour/IUG-Training-Task-03_Part02) |
| **Task 04** | Form Validation & Database Integrity | [![GitHub](https://img.shields.io/badge/GitHub-Task_04-green)](https://github.com/HasanSammour/IUG-Training-Task-04) |
| **Task 05** | Category System & Enhanced UI | [![GitHub](https://img.shields.io/badge/GitHub-Task_05-orange)](https://github.com/HasanSammour/IUG-Training-Task-05) |
| **Task 06** | Many-to-Many Relationships | [![GitHub](https://img.shields.io/badge/GitHub-Task_06-purple)](https://github.com/HasanSammour/IUG-Training-Task-06) |
| **Task 07** | Authentication & Authorization | [![GitHub](https://img.shields.io/badge/GitHub-Task_07-red)](https://github.com/HasanSammour/IUG-Training-Task-07) |
| **Task 08** | Layout & Dashboard | [![GitHub](https://img.shields.io/badge/GitHub-Task_08-teal)](https://github.com/HasanSammour/IUG-Training-Task-08) |
| **Task 09** | Products Listing Pro | [![GitHub](https://img.shields.io/badge/GitHub-Task_09-ff69b4)](https://github.com/HasanSammour/IUG-Training-Task-09) |


---

## 🎯 Learning Outcomes

### **Technical Skills:**
- ✅ **Dynamic Query Building** – Complex filtering with Eloquent
- ✅ **Query String Management** – Persistent filtering across pages
- ✅ **Form Design** – Professional filter interfaces
- ✅ **User Experience** – Intuitive filter management
- ✅ **Performance** – Optimized database queries

### **Real-world Application:**
- Production-ready product management
- Enterprise-level filtering systems
- Scalable search implementation
- Professional UI/UX patterns

---

## 👨‍💻 Author

**Hasan Younis Sammour**  
Laravel Advanced Filtering Implementation  
🔗 GitHub: [https://github.com/HasanSammour](https://github.com/HasanSammour)  
📧 Email: hasansammour01@gmail.com  
🎓 University Training – Laravel {Back-End} Development

---

⭐ **Star this project if you found the advanced filtering implementation helpful!**

---

**Happy Coding with Laravel! 🚀**

