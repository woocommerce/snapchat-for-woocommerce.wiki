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


### Snapchat card should appear in the “Channels” section on the Marketing > Overview page with setup option




**Steps to Test:**


2. Ensure WooCommerce and the Snapchat for WooCommerce plugin are installed and activated.
3. Navigate to **Marketing > Overview** from the left admin menu.
4. Scroll to the **Channels** section.

**Expected Result:**

* The **“Snapchat”** is visible under the **Channels** section.
* The card includes a **button** to begin plugin setup 
* Clicking the button should redirect to the Snapchat for WooCommerce plugin onboarding/setup page screen.

<img width="1719" height="556" alt="Screenshot 2025-08-12 at 6 04 14 PM" src="https://github.com/user-attachments/assets/a40859aa-7d57-4588-bd4e-3cd6da9526f5" />


-----




