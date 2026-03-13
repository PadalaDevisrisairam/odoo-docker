# Odoo Addon Architecture Analysis
## Complete Structure & Architectural Layers

---

## Overview

This document provides a comprehensive breakdown of the Odoo addon architecture as implemented in the OpenEduCat project. The typical Odoo addon follows a consistent structure that separates concerns across different layers: Frontend, Backend, Routing, Database Models, and Database Operations.

---

## Standard Addon Folder Structure

```
addon_name/
├── __init__.py                 # Model imports (connects Python files)
├── __manifest__.py             # Addon metadata & declarations
├── __pycache__/               # Compiled Python cache (auto-generated)
├── models/                    # DATABASE LAYER (Models, Fields, Business Logic)
│   ├── __init__.py           # Imports all model classes
│   ├── model_name.py         # Individual model definitions
│   └── ...
├── views/                     # FRONTEND LAYER (UI Templates, Forms, Lists)
│   ├── model_name_view.xml   # Form, List, Kanban, Search views
│   └── ...
├── controllers/               # BACKEND LAYER (HTTP Routes, URL Handling)
│   ├── __init__.py
│   ├── main.py               # Route handlers and API endpoints
│   └── ...
├── static/                    # FRONTEND ASSETS (CSS, JavaScript, Images)
│   ├── description/          # Module description images
│   ├── img/                  # Assets and images
│   ├── js/                   # JavaScript widgets and interactions
│   └── scss/                 # SCSS stylesheets
├── security/                  # ACCESS CONTROL & PERMISSIONS
│   ├── ir.model.access.csv   # Record-level access rules (CRUD permissions)
│   ├── op_security.xml       # Record rules and security groups
│   └── ...
├── data/                      # INITIALIZATION DATA
│   ├── model_data.xml        # Default data seeding
│   └── ...
├── demo/                      # DEMO DATA (for development/testing)
│   ├── demo_records.xml
│   └── ...
├── wizard/                    # TRANSIENT MODELS (Temporary multi-step forms)
│   ├── wizard_name.py        # Wizard model definition
│   └── wizard_name_view.xml  # Wizard UI
├── report/                    # REPORTING & PDF GENERATION
│   ├── report_menu.xml       # Report definitions
│   ├── report_template.xml   # Report layouts
│   └── ...
├── tests/                     # UNIT & INTEGRATION TESTS
│   ├── test_model.py
│   └── ...
├── i18n/                      # INTERNATIONALIZATION (Multi-language support)
│   └── addon_name.pot        # Translation files
├── menus/                     # MENU DEFINITIONS (Navigation structure)
│   └── menu_name.xml         # Menu items and actions
└── README.rst                 # Addon documentation
```

---

## 3. ARCHITECTURAL LAYERS BREAKDOWN

### 1. DATABASE LAYER (Models)
**Location:** `models/` directory

**Purpose:** Define data structures, relationships, and business logic

**Key Files & Responsibilities:**

| File Type | Purpose | Example |
|-----------|---------|---------|
| `*.py` | Model Definition | `models/student.py`, `models/poll.py` |

**Component Details:**

```python
# models/poll.py - Example Model Definition
# =============================================

from odoo import models, fields, api

class OpPoll(models.Model):
    # --- TABLE DEFINITION ---
    _name = 'op.poll'                    # Database table name (underscores)
    _description = 'Student Poll'         # Human-readable name
    _inherit = 'mail.thread'              # Inherit features from other models
    _rec_name = 'name'                    # Field to display in dropdowns
    
    # --- FIELD DEFINITIONS (DATABASE COLUMNS) ---
    name = fields.Char(string='Question', required=True)
    option_ids = fields.One2many(       # One-to-Many relationship
        'op.poll.option',               # Target model
        'poll_id',                      # Foreign key field on target
        string='Options'                # Field label
    )
    state = fields.Selection(           # Choice field
        [('draft', 'Draft'), ('open', 'Open'), ('closed', 'Closed')],
        default='draft',
        string='Status',
        tracking=True                   # Track changes in audit log
    )
    
    # --- BUSINESS LOGIC METHODS ---
    def action_open(self):
        """Action button handler - executed when button clicked"""
        for rec in self:
            rec.state = 'open'
    
    @api.depends('option_ids')
    def _compute_total_votes(self):
        """Computed field - automatically calculated"""
        for rec in self:
            rec.total_votes = sum(rec.option_ids.mapped('votes'))
    
    # --- DATABASE OPERATIONS ---
    @api.model
    def create(self, vals):
        """Intercept create operation - custom logic before saving"""
        return super().create(vals)
    
    def write(self, vals):
        """Intercept update operation - custom logic before saving"""
        return super().write(vals)
    
    def unlink(self):
        """Intercept delete operation - custom logic before deletion"""
        return super().unlink()


class OpPollOption(models.Model):
    _name = 'op.poll.option'
    _description = 'Poll Option'
    
    name = fields.Char(string='Option Text', required=True)
    poll_id = fields.Many2one(          # Many-to-One relationship
        'op.poll',
        string='Poll',
        ondelete='cascade'              # Delete option when poll deleted
    )
    votes = fields.Integer(string='Vote Count', default=0)
```

**Key Relationships:**
- **Many2one:** Foreign key (Option → Poll) - Multiple options per poll
- **One2many:** Reverse relationship (Poll → Options) - Access options from poll
- **Many2many:** Junction table relationships (Students ↔ Courses)

**Import Structure:**

```python
# models/__init__.py - Register all models
from . import activity
from . import activity_type
from . import student
```

---

### 2. FRONTEND LAYER (Views & Templates)
**Location:** `views/` directory and `static/` directory

**Purpose:** Define UI representations of data and user interactions

#### A. View Definitions (XML)
**Files:** `model_name_view.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <!-- TREE VIEW (List/Table) -->
    <record id="view_op_poll_tree" model="ir.ui.view">
        <field name="name">op.poll.tree</field>
        <field name="model">op.poll</field>          <!-- Links to model -->
        <field name="arch" type="xml">
            <tree string="Polls" editable="top">    <!-- editable allows inline editing -->
                <field name="name"/>                <!-- Display this field as column -->
                <field name="state" widget="badge"  <!-- Use badge widget -->
                    decoration-success="state == 'open'"     <!-- Conditional formatting -->
                    decoration-danger="state == 'closed'"/>
            </tree>
        </field>
    </record>

    <!-- FORM VIEW (Detail/Edit) -->
    <record id="view_op_poll_form" model="ir.ui.view">
        <field name="name">op.poll.form</field>
        <field name="model">op.poll</field>
        <field name="arch" type="xml">
            <form string="Poll">
                <header>
                    <!-- ACTION BUTTONS - Call backend methods -->
                    <button name="action_open" 
                            string="Open Poll" 
                            type="object"               <!-- Calls Python method -->
                            invisible="state != 'draft'"  <!-- Conditional visibility -->
                            class="oe_highlight"/>
                    
                    <!-- STATUS BAR -->
                    <field name="state" widget="statusbar" 
                           statusbar_visible="draft,open,closed"/>
                </header>
                
                <sheet>
                    <!-- TITLE SECTION -->
                    <div class="oe_title">
                        <h1>
                            <field name="name" placeholder="Enter Poll Question..."/>
                        </h1>
                    </div>
                    
                    <!-- TABS/PAGES -->
                    <notebook>
                        <page string="Options" name="options">
                            <!-- NESTED FORM (One2many field) -->
                            <field name="option_ids">
                                <tree editable="bottom">  <!-- Bottom = add row at bottom -->
                                    <field name="name"/>
                                    <field name="votes" readonly="1"/>  <!-- Read-only field -->
                                </tree>
                            </field>
                        </page>
                    </notebook>
                </sheet>
            </form>
        </field>
    </record>

    <!-- SEARCH VIEW (Filters & Sorting) -->
    <record id="view_op_poll_search" model="ir.ui.view">
        <field name="name">op.poll.search</field>
        <field name="model">op.poll</field>
        <field name="arch" type="xml">
            <search>
                <!-- SEARCH FIELDS -->
                <field name="name" string="Question" filter_domain="['|', ('name', 'ilike', self)]"/>
                
                <!-- FILTERS -->
                <filter name="draft_polls" string="Draft" domain="[('state', '=', 'draft')]"/>
                <filter name="open_polls" string="Open" domain="[('state', '=', 'open')]"/>
                <filter name="closed_polls" string="Closed" domain="[('state', '=', 'closed')]"/>
                
                <!-- GROUP BY -->
                <group string="Group By">
                    <filter name="group_by_state" string="State" context="{'group_by': 'state'}"/>
                </group>
            </search>
        </field>
    </record>

    <!-- KANBAN VIEW (Card/Board view) -->
    <record id="kanban_view_student" model="ir.ui.view">
        <field name="name">Student Kanban</field>
        <field name="model">op.student</field>
        <field name="arch" type="xml">
            <kanban>
                <field name="id"/>
                <field name="image_1920"/>
                <templates>
                    <t t-name="kanban-box">
                        <div class="oe_kanban_global_click">
                            <img t-att-src="kanban_image('op.student', 'image_1920', record.id.raw_value)"/>
                            <h4><field name="name"/></h4>
                        </div>
                    </t>
                </templates>
            </kanban>
        </field>
    </record>

    <!-- ACTION WINDOW (Link view to menu) -->
    <record id="action_op_poll" model="ir.actions.act_window">
        <field name="name">Polls</field>                      <!-- Menu label -->
        <field name="res_model">op.poll</field>              <!-- Model to display -->
        <field name="view_mode">tree,form</field>            <!-- View order -->
        <field name="view_id" ref="view_op_poll_tree"/>      <!-- Default view -->
    </record>

    <!-- MENU ITEM (Navigation) -->
    <menuitem id="menu_op_poll" 
              name="Polls" 
              action="action_op_poll"
              parent="menu_parent_id"
              sequence="10"/>
</odoo>
```

**View Types:**
| Type | Purpose | Use Case |
|------|---------|----------|
| `tree` | List/Table view | Browse multiple records |
| `form` | Detail/Edit view | Create & edit individual records |
| `search` | Filter & search | Find specific records |
| `kanban` | Card/Board view | Visual organization |
| `calendar` | Calendar view | Time-based data |
| `graph` | Charts & analytics | Data visualization |
| `pivot` | Pivot tables | Data analysis |

#### B. Static Assets (Frontend Code)
**Files:** `static/src/js/*.js`, `static/src/scss/*.scss`

```javascript
// static/src/js/dashboard_ext.js
// ================================
// Custom JavaScript widget for frontend interactivity

odoo.define('openeducat_core.dashboard_extension', function(require) {
    'use strict';
    
    var AbstractAction = require('web.AbstractAction');
    var core = require('web.core');
    
    var CustomWidget = AbstractAction.extend({
        template: 'CustomDashboard',
        
        init: function(parent, action) {
            this._super(parent, action);
            this.data = action.params.data;
        },
        
        start: function() {
            this._super();
            this._render_dashboard();
        },
        
        _render_dashboard: function() {
            // JavaScript logic for dynamic UI updates
            $('button.poll-btn').on('click', function() {
                // Handle button click
            });
        }
    });
    
    return CustomWidget;
});
```

```scss
// static/src/scss/base.scss
// ==========================
// Styling for the addon

.oe_poll_container {
    padding: 20px;
    background-color: #f5f5f5;
    border-radius: 4px;
    
    .poll-option {
        margin: 10px 0;
        padding: 10px;
        background: white;
        border-left: 4px solid #007bff;
        
        &:hover {
            background: #f9f9f9;
        }
    }
}
```

---

### 3. BACKEND LAYER (Controllers & Routing)
**Location:** `controllers/` directory

**Purpose:** Handle HTTP requests, define URL routes, manage page logic

```python
# controllers/app_main.py
# =======================

from odoo import http
from odoo.http import request
import json

class OpeneducatController(http.Controller):
    
    # --- ROUTE DEFINITION ---
    @http.route('/openeducat/dashboard', auth='user', website=True)
    def dashboard(self, **kwargs):
        """
        HTTP Route Handler
        
        Args:
            auth='user': Require login
            website=True: Website page (not backend)
        
        Returns: Rendered HTML response
        """
        # Get current user
        user = request.env.user
        
        # Query database
        polls = request.env['op.poll'].search([])
        students = request.env['op.student'].search([])
        
        # Prepare context data
        context = {
            'polls': polls,
            'students': students,
            'user': user
        }
        
        # Render and return template
        return request.render('openeducat_core.dashboard_template', context)
    
    # --- AUTHENTICATION/REDIRECT LOGIC ---
    @http.route()
    def web_login(self, redirect=None, *args, **kw):
        """Override login to redirect based on user role"""
        response = super(OpeneducatHome, self).web_login(
            redirect=redirect, *args, **kw)
        
        if request.params['login_success']:
            user = request.env['res.users'].browse(request.uid)
            
            # Role-based redirect
            if user.is_parent:
                redirect = '/my/child'
            else:
                redirect = '/my'
            
            return werkzeug.utils.redirect(redirect)
        
        return response
    
    # --- JSON API ENDPOINT ---
    @http.route('/openeducat/api/polls', auth='user', type='json')
    def get_polls_json(self):
        """JSON API endpoint for frontend JavaScript"""
        polls = request.env['op.poll'].search([])
        return {
            'status': 'success',
            'data': [
                {
                    'id': p.id,
                    'name': p.name,
                    'state': p.state,
                    'option_count': len(p.option_ids)
                } for p in polls
            ]
        }
    
    # --- FORM SUBMISSION HANDLER ---
    @http.route('/openeducat/submit/poll', auth='user', type='http', methods=['POST'])
    def submit_poll_answer(self):
        """Handle form submission"""
        poll_id = int(request.httprequest.form.get('poll_id'))
        option_id = int(request.httprequest.form.get('option_id'))
        
        # Update database
        option = request.env['op.poll.option'].browse(option_id)
        option.votes += 1
        
        return request.redirect('/openeducat/dashboard')
```

**Route Types:**

| Decorator | Purpose | Response | Use Case |
|-----------|---------|----------|----------|
| `@http.route()` (default) | Page request | HTML | Websites/portals |
| `@http.route(type='json')` | API request | JSON | Frontend JavaScript |
| `@http.route(type='http')` | Form submission | Redirect/HTML | Form processing |

**Authentication Options:**

| Option | Requirement |
|--------|-------------|
| `auth='public'` | No login required |
| `auth='user'` | Login required |
| `auth='api'` | API token |

---

### 4. ACCESS CONTROL & SECURITY
**Location:** `security/` directory

#### A. Model-Level Access Control
**File:** `security/ir.model.access.csv`

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_op_poll,op.poll,model_op_poll,base.group_user,1,1,1,1
access_op_poll_option,op.poll.option,model_op_poll_option,base.group_user,1,1,1,1
```

**Format Explanation:**
- `id`: Unique identifier
- `name`: Human-readable name
- `model_id:id`: Model being controlled (model_ + model_name)
- `group_id:id`: User group (base.group_user = all users)
- `perm_read`: Can view records (1=yes, 0=no)
- `perm_write`: Can edit records
- `perm_create`: Can create records
- `perm_unlink`: Can delete records

#### B. Record-Level Security Rules
**File:** `security/op_security.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <!-- SECURITY GROUPS -->
    <record id="group_op_poll_admin" model="res.groups">
        <field name="name">Poll Administrator</field>
        <field name="category_id" ref="base.module_category_poll"/>
    </record>
    
    <!-- RECORD RULES (Row-level access control) -->
    <record id="rule_op_poll_own" model="ir.rule">
        <field name="name">Poll: Own Polls Only</field>
        <field name="model_id" ref="model_op_poll"/>
        <field name="domain_force">[('create_uid', '=', user.id)]</field>
        <!-- Users can only see polls they created -->
        <field name="groups" eval="[(4, ref('base.group_user'))]"/>
    </record>
    
    <record id="rule_op_poll_admin_all" model="ir.rule">
        <field name="name">Poll: Admin Can See All</field>
        <field name="model_id" ref="model_op_poll"/>
        <field name="domain_force">[(1, '=', 1)]</field>
        <!-- Admins can see all polls -->
        <field name="groups" eval="[(4, ref('group_op_poll_admin'))]"/>
    </record>
</odoo>
```

---

### 5. DATA MANAGEMENT
**Location:** `data/`, `demo/` directories

#### A. Initial Data (Production Data)
**File:** `data/activity_type_data.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <data noupdate="1">
        <!-- noupdate="1" means don't overwrite on module updates -->
        
        <record id="op_activity_type_1" model="op.activity.type">
            <field name="name">Presentation</field>
        </record>
        
        <record id="op_activity_type_2" model="op.activity.type">
            <field name="name">Late Application</field>
        </record>
        
        <record id="op_activity_type_3" model="op.activity.type">
            <field name="name">Migration</field>
        </record>
    </data>
</odoo>
```

#### B. Demo Data (Development/Testing)
**File:** `demo/demo_records.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <data>
        <!-- Demo data: Created fresh on each module install -->
        
        <record id="demo_student_1" model="op.student">
            <field name="name">John Doe</field>
            <field name="email">john@example.com</field>
            <field name="batch_id" ref="demo_batch_1"/>
        </record>
        
        <record id="demo_poll_1" model="op.poll">
            <field name="name">Best Teaching Method?</field>
            <field name="state">open</field>
        </record>
        
        <record id="demo_poll_option_1" model="op.poll.option">
            <field name="name">Lecture</field>
            <field name="poll_id" ref="demo_poll_1"/>
            <field name="votes">5</field>
        </record>
    </data>
</odoo>
```

---

### 6. TRANSIENT MODELS (Wizards)
**Location:** `wizard/` directory

**Purpose:** Multi-step temporary forms for data processing

```python
# wizard/faculty_create_user_wizard.py
# ====================================

class FacultyCreateUserWizard(models.TransientModel):
    """Temporary model - exists only during wizard execution"""
    
    _name = 'faculty.create.user.wizard'
    _description = 'Create User from Faculty'
    
    # Temporary fields
    faculty_id = fields.Many2one('op.faculty', 'Faculty', required=True)
    username = fields.Char('Username', required=True)
    email = fields.Char('Email', required=True)
    
    def action_create_user(self):
        """Execute wizard action"""
        # Create actual user record
        user = self.env['res.users'].create({
            'name': self.faculty_id.name,
            'login': self.username,
            'email': self.email
        })
        
        # Return action to view new user
        return {
            'type': 'ir.actions.act_window',
            'res_model': 'res.users',
            'res_id': user.id,
            'view_mode': 'form',
        }
```

```xml
<!-- wizard/faculty_create_user_wizard_view.xml -->
<record id="view_faculty_create_user_wizard_form" model="ir.ui.view">
    <field name="name">faculty.create.user.wizard.form</field>
    <field name="model">faculty.create.user.wizard</field>
    <field name="arch" type="xml">
        <form string="Create User">
            <group>
                <field name="faculty_id"/>
                <field name="username"/>
                <field name="email"/>
            </group>
            <footer>
                <button name="action_create_user" string="Create User" type="object" class="oe_highlight"/>
                <button string="Cancel" special="cancel"/>
            </footer>
        </form>
    </field>
</record>

<record id="action_faculty_create_user_wizard" model="ir.actions.act_window">
    <field name="name">Create User</field>
    <field name="res_model">faculty.create.user.wizard</field>
    <field name="view_mode">form</field>
    <field name="target">new</field>
</record>
```

---

### 7. ADDON INITIALIZATION
**File:** `__manifest__.py`

```python
{
    # === METADATA ===
    'name': 'OpenEduCat Poll Addon',
    'version': '1.0',
    'category': 'Education',
    'summary': 'Create and manage polls',
    'author': 'OpenEduCat Inc',
    'website': 'https://www.openeducat.org',
    'license': 'LGPL-3',
    
    # === DEPENDENCIES ===
    'depends': [
        'base',                  # Core Odoo
        'openeducat_core',      # Dependencies on other addons
        'website'
    ],
    
    # === DATA FILES (Load order matters!) ===
    'data': [
        # 1. Security first
        'security/ir.model.access.csv',
        'security/op_security.xml',
        
        # 2. Views second
        'views/poll_view.xml',
        'views/poll_option_view.xml',
        
        # 3. Data/menus last
        'data/poll_data.xml',
        'menus/menu.xml',
    ],
    
    # === DEMO DATA ===
    'demo': [
        'demo/demo_data.xml',
    ],
    
    # === SETTINGS ===
    'installable': True,        # Can be installed
    'application': True,        # Appears as app (not just dependency)
    'auto_install': False,      # Don't auto-install
    'external_dependencies': {  # Python packages
        'python': ['requests', 'lxml'],
    },
}
```

---

## DATABASE OPERATIONS FLOW

### Complete Workflow: From Frontend to Database

```
1. USER INTERACTION (Frontend - JavaScript)
   ↓
   Button click / Form submission
   ↓

2. HTTP REQUEST (Controller/Router)
   ↓
   @http.route() → controller method
   ↓

3. DATABASE QUERY (ORM)
   ↓
   request.env['op.poll'].search() / browse() / create() / write()
   ↓

4. MODEL METHODS (Business Logic)
   ↓
   create() → validate → save to database
   write() → validate → update database
   unlink() → check permissions → delete from database
   ↓

5. DATABASE (PostgreSQL)
   ↓
   INSERT / UPDATE / DELETE operations
   ↓

6. RESPONSE BACK (Render Template)
   ↓
   return request.render('template.html', context)
   ↓

7. FRONTEND DISPLAY (Browser)
   ↓
   User sees updated data
```

### Example: Create a Poll

```python
# Step 1: Form submitted from frontend
@http.route('/openeducat/create/poll', type='http', auth='user', methods=['POST'])
def create_poll(self):
    # Step 2: Extract form data
    poll_name = request.httprequest.form.get('poll_name')
    
    # Step 3: Call model's create method
    poll = request.env['op.poll'].create({
        'name': poll_name,
        'state': 'draft'
    })
    
    # Step 4: Model.create() executes:
    # - Trigger create() method if overridden
    # - Run @api.constrains validations
    # - INSERT into database
    
    # Step 5: Return response
    return request.redirect(f'/openeducat/polls/{poll.id}')
```

---

## 8. COMPARISON: 3 MAJOR ADDONS

### A. op_poll_addon (Simple/Frontend-focused)
- **Purpose:** Manage polls
- **Complexity:** Low
- **Key Features:**
  - Simple models (Poll, PollOption)
  - Basic views (Form, Tree)
  - No controllers (no custom routes)
  - Security/access control only
- **Architecture:** Database-focused
- **Best For:** Learning basic addon structure

**Files:**
```
op_poll_addon/
├── models/poll.py           # 2 models: Poll, PollOption
├── views/poll_view.xml      # Tree, Form, Action
├── security/ir.model.access.csv
└── __manifest__.py
```

---

### B. openeducat_activity (Medium Complexity)
- **Purpose:** Manage student activities and activity types
- **Complexity:** Medium
- **Key Features:**
  - Multiple models (Activity, ActivityType, StudentActivity)
  - Rich views with relationships
  - Demo data
  - Security rules
- **Architecture:** Database + Frontend heavy
- **Best For:** Typical addon with relationships

**Files:**
```
openeducat_activity/
├── models/
│   ├── activity.py
│   ├── activity_type.py
│   └── student.py
├── views/
│   ├── activity_view.xml
│   ├── activity_type_view.xml
│   └── student_view.xml
├── data/activity_type_data.xml
├── demo/
├── security/
└── __manifest__.py
```

---

### C. openeducat_core (Complex/Backend-heavy)
- **Purpose:** Core educational management system
- **Complexity:** High
- **Key Features:**
  - 15+ models (Student, Faculty, Course, Batch, etc.)
  - Complex relationships and validations
  - Controllers for custom pages/APIs
  - Reports and wizards
  - Static assets (JS, CSS)
  - Extensive demo data
  - Custom security rules
- **Architecture:** Full-stack (Database + Backend + Frontend)
- **Best For:** Complex business logic

**Files:**
```
openeducat_core/
├── models/ (15+ models)
│   ├── student.py
│   ├── faculty.py
│   ├── course.py
│   ├── batch.py
│   └── ...
├── views/ (15+ XML files)
├── controllers/app_main.py  # Custom routing
├── wizard/ (3 wizards)
├── report/
├── security/
├── static/
│   ├── src/js/
│   ├── src/scss/
│   └── img/
├── data/ & demo/
└── __manifest__.py
```

---

## 9. KEY RELATIONSHIPS & PATTERNS

### Model Relationships

```python
# ONE2MANY (Parent → Child)
# Teacher has many Students
class OpFaculty(models.Model):
    _name = 'op.faculty'
    student_ids = fields.One2many(
        'op.student',           # Child model
        'faculty_id',           # FK field in child
        string='Students'
    )

# MANY2ONE (Child → Parent)
# Student belongs to one Faculty
class OpStudent(models.Model):
    _name = 'op.student'
    faculty_id = fields.Many2one(
        'op.faculty',
        string='Faculty'
    )

# MANY2MANY (Symmetric)
# Students have many Courses, Courses have many Students
class OpStudent(models.Model):
    course_ids = fields.Many2many(
        'op.course',
        'student_course_rel',    # Junction table
        'student_id',
        'course_id',
        string='Courses'
    )
```

### Common Field Types

```python
fields.Char()              # Short text
fields.Text()              # Long text
fields.Integer()           # Whole number
fields.Float()             # Decimal number
fields.Boolean()           # True/False
fields.Date()              # Date only YYYY-MM-DD
fields.Datetime()          # Date + Time
fields.Selection()         # Dropdown choices
fields.Many2one()          # Link to other record
fields.One2many()          # Multiple linked records
fields.Many2many()         # Symmetric relationship
fields.Binary()            # File upload
fields.Image()             # Image file
fields.Html()              # Rich text
fields.email()             # Email validation
```

---

## 10. COMMON PATTERNS & BEST PRACTICES

### Pattern 1: Search, Filter, Update
```python
@http.route('/update/polls', auth='user', type='object')
def batch_update_polls(self):
    # Search: Find records matching criteria
    open_polls = self.env['op.poll'].search([
        ('state', '=', 'open'),
        ('created_date', '<', date.today())
    ])
    
    # Update: Modify matching records
    open_polls.write({
        'state': 'closed'
    })
```

### Pattern 2: Many2one Display & Filtering
```xml
<!-- In view -->
<field name="faculty_id" options="{'no_create': True}"/>
<!-- Can't create faculty from dropdown, no_open=True to prevent opening form -->

<field name="faculty_id" options="{'no_open': True}"/>
```

### Pattern 3: Computed Fields
```python
class OpCourse(models.Model):
    name = fields.Char()
    student_ids = fields.One2many('op.student', 'course_id')
    
    # Automatically computed
    @api.depends('student_ids')
    def _compute_student_count(self):
        for course in self:
            course.student_count = len(course.student_ids)
    
    student_count = fields.Integer(compute='_compute_student_count', store=True)
    # store=True means save in database (faster to search)
```

### Pattern 4: Constraints & Validations
```python
class OpStudent(models.Model):
    roll_number = fields.Char()
    batch_id = fields.Many2one('op.batch')
    
    # Unique constraint at database level
    _sql_constraints = [
        ('unique_roll_batch', 'unique(roll_number, batch_id)',
         'Roll number must be unique per batch!')
    ]
    
    # Python constraint (more flexible)
    @api.constrains('roll_number', 'batch_id')
    def _check_unique_roll(self):
        for rec in self:
            existing = self.search([
                ('roll_number', '=', rec.roll_number),
                ('batch_id', '=', rec.batch_id),
                ('id', '!=', rec.id)
            ])
            if existing:
                raise ValidationError('Roll number already exists in this batch!')
```

---

## 11. DEBUGGING & TESTING

### Testing Models
```python
# models/test_poll.py
from odoo.tests.common import TransactionCase

class TestPoll(TransactionCase):
    
    def setUp(self):
        super().setUp()
        self.poll = self.env['op.poll'].create({
            'name': 'Test Poll'
        })
    
    def test_poll_creation(self):
        """Test that poll is created correctly"""
        self.assertEqual(self.poll.state, 'draft')
        self.assertEqual(self.poll.name, 'Test Poll')
    
    def test_poll_state_change(self):
        """Test state transitions"""
        self.poll.action_open()
        self.assertEqual(self.poll.state, 'open')
```

### Debugging in Console
```python
# Log to console
_logger = logging.getLogger(__name__)
_logger.info(f"Poll state: {self.state}")

# Use ipdb
import ipdb; ipdb.set_trace()

# Print to server output
print(f"DEBUG: {self.name}")
```

---

## Summary: Architecture at a Glance

| Layer | Location | Files | Technology | Purpose |
|-------|----------|-------|-----------|---------|
| **Database** | `models/` | `*.py` | Python, PostgreSQL | Define data structure & business logic |
| **Frontend** | `views/`,`static/` | `*.xml`, `*.js`, `*.scss` | XML, Qweb, JavaScript, SCSS | UI & styling |
| **Backend/Routing** | `controllers/` | `*.py` | Python, HTTP routes | URL handling & API |
| **Security** | `security/` | `*.csv`, `*.xml` | CSV, XML | Access control |
| **Data** | `data/`, `demo/` | `*.xml` | XML | Initial & demo data |
| **Transient** | `wizard/` | `*.py`, `*.xml` | Python, XML | Multi-step forms |
| **Reports** | `report/` | `*.xml`, `*.py` | XML, Python | PDF generation |
| **Config** | Root | `__manifest__.py` | Python dictionary | Addon metadata |

---

## Next Steps for Your Own Addon

1. **Start Simple:** Create just models + views (like op_poll_addon)
2. **Add Controllers:** If you need custom pages/APIs
3. **Add Security:** Lock down who can access what
4. **Add Wizards:** For complex multi-step processes
5. **Add Reports:** For document generation
6. **Add Tests:** Ensure your code works

Good luck building your Odoo addons!
