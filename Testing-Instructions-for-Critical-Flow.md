**Please follow the below instructions to execute/run cases mentioned in the critical flow.**



### Plugin Activation Behaviour – Snapchat for WooCommerce (Dependency on WooCommerce)


Verify that the Snapchat for WooCommerce plugin cannot be activated if WooCommerce is not installed/active, and can be activated successfully when WooCommerce is active.



**Steps to Test:**

**Scenario 1 – WooCommerce Not Installed/Active**

1. Navigate to **Plugins → Add New** in WordPress admin.
2. Install the **Snapchat for WooCommerce** plugin from the WordPress.org repository or plugin zip file(but do not install WooCommerce).
3. Attempt to **Activate** the Snapchat for WooCommerce plugin.

**Scenario 2 – WooCommerce Installed and Active**

1. Install and activate the **WooCommerce** plugin.
2. Install the **Snapchat for WooCommerce** plugin (if not already installed).
3. Activate the Snapchat for WooCommerce plugin.



**Expected Result:**

* **Scenario 1:**

  * Activation should be blocked.
  * An admin notice/message should appear indicating that WooCommerce is required for Snapchat for WooCommerce to function. 

* **Scenario 2:**

  * Plugin should activate successfully without any errors.
  * Snapchat settings/options should appear under Marketing.

<img width="1672" height="311" alt="Screenshot 2025-08-12 at 5 29 56 PM" src="https://github.com/user-attachments/assets/aab69a3d-d0a3-40ee-8486-2913602d97a7" />


***

### Snapchat menu should appear under WooCommerce > Marketing 

**Steps to Test:**

1. Activate the **Snapchat for WooCommerce** plugin.
2. Navigate to **WooCommerce > Marketing** in the left admin menu.

**Expected Result:**
A new menu item labelled **“Snapchat”** appears under **WooCommerce > Marketing**.

----


### Snapchat card should appear in the “Channels” section on the Marketing > Overview page with setup option

**Steps to Test:**


2. Ensure WooCommerce and the Snapchat for WooCommerce plugin are installed and activated.
3. Navigate to **Marketing > Overview** from the left admin menu.
4. Scroll to the **Channels** section.

**Expected Result:**

* The **“Snapchat”** is visible under the **Channels** section.
* The card includes a **button** to begin plugin setup 
* Clicking the button should redirect to the Snapchat for WooCommerce plugin onboarding/setup page screen.


<img width="958" height="347" alt="Screenshot 2025-08-12 at 6 06 51 PM" src="https://github.com/user-attachments/assets/821fa7f8-a612-4d14-8664-cbe4c2623015" />

----


### Clicking on “Snapchat” should open the “Set up your accounts” screen.

**Steps to Test:**

1. Go to **Dashboard > Marketing** in the WordPress admin dashboard.
2. Click on the **“Snapchat”** card under the **Channels** section, or click the **Snapchat** menu item under Marketing.

**Expected Result:**

* The user is redirected to the **“Set up your accounts”** screen.
* This screen provides step-by-step guidance for the merchant to complete the initial configuration, such as connecting a **WordPress.com account** and a **Snapchat** account.

<img width="1236" height="623" alt="Screenshot 2025-08-12 at 6 26 16 PM" src="https://github.com/user-attachments/assets/6ffd27cf-b9fa-4b01-b986-d4f99766764f" />

---



### WordPress.com connection in “Set up your accounts” screen should display a connected status with email after successful connection

**Preconditions:**

* WooCommerce and Snapchat for WooCommerce plugins are installed and activated.
* Snapchat for WooCommerce plugin is not yet fully configured.

**Steps to Test:**

1. Navigate to Marketing in the WordPress admin dashboard.
2. Click on the **Snapchat** tab Marketing.
3. On the **“Set up your accounts”** screen, locate the **WordPress.com** card.
4. Click the **Connect** button on the WordPress.com card.
5. Follow the authentication and authorization process to connect a WordPress.com account.

**Expected Result:**

* After successful connection, the WordPress.com card updates to show:

  * A **green checkmark** indicating the connection status.
  * The **connected WordPress.com account’s email address** displayed within the card.



<img width="1233" height="412" alt="Screenshot 2025-08-12 at 6 38 46 PM" src="https://github.com/user-attachments/assets/d3ea47e2-0559-47a5-92fe-6b4a74005506" />

---









