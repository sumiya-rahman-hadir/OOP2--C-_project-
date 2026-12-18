# CampuStore

**CampuStore** is a C# Windows Forms desktop marketplace application designed for campus shopping. Built with **MetroModernUI**, it provides role-based dashboards and workflows for students, vendors, and administrators.

## Key Features

* **Authentication & Account Management**
  * User login (`loginForm.cs`) and new account registration (`SignupForm.cs`)
  * Session state management (`SessionData.cs`)
  * Profile editing (`EditInfo.cs`), password changes (`ChangePass.cs`), and account preferences (`settings.cs`)
* **Student / Customer Portal**
  * Dedicated student dashboard (`studentDash.cs`) and overview screens (`Dashboard.cs`, `Dashboard1.cs`, `dash.cs`)
  * Shopping cart functionality (`Cart.cs`)
  * Order tracking and management (`OrdersForm.cs`)
* **Vendor & Sales Management**
  * Vendor portal and store information management (`Vendor.cs`, `VendorInfo.cs`)
  * Product listing creation (`NewProduct.cs`)
  * Sales tracking and business logic (`Salers.cs`, `Sales1.cs`, `SalesLogic.cs`)
* **Admin Panel**
  * Administrative dashboard (`AdminDashboard.cs`, `AdminPage.cs`)
  * User management (`AdminPageUsers.cs`)
  * System and admin settings (`AdminSettings.cs`)

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Language** | C# |
| **Framework** | .NET Windows Forms |
| **UI Library** | MetroModernUI (`1.4.0.0` / `MetroFramework`) |
| **Data Access** | `DataAccess.cs`, `CampuStoreDataSet.xsd`, `App.config` |
| **Project Format** | Visual Studio Solution (`CampuStore.sln`, `CampuStore.csproj`) |

## Project Structure

```text
CampusTore-main/
├── CampuStore.sln              # Visual Studio solution file
├── CampuStore.csproj           # Project configuration
├── Program.cs                  # Application entry point
├── App.config                  # Application & database connection config
├── DataAccess.cs               # Database access helper
├── CampuStoreDataSet.xsd       # Typed DataSet schema
├── SessionData.cs              # Active user session handler
├── SalesLogic.cs               # Sales processing logic
├── loginForm.cs / SignupForm.cs
├── studentDash.cs / Cart.cs / OrdersForm.cs
├── Vendor.cs / VendorInfo.cs / NewProduct.cs / Sales1.cs
├── AdminDashboard.cs / AdminPage.cs / AdminPageUsers.cs / AdminSettings.cs
├── Properties/                 # Assembly info, resources, and app settings
├── Resources/                  # UI images and icons
└── packages/                   # MetroModernUI 1.4.0.0 NuGet package
