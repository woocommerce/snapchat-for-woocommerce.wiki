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

### Snapchat menu should appear under the Marketing tab. 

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




### Snapchat account connection card in the “Set up your accounts” screen should display account details after successful connection

**Preconditions:**

* Snapchat for WooCommerce plugin is not yet fully configured.
* WordPress.com account is already connected.

**Steps to Test:**

1. Navigate to Marketing > Snapchat in the WordPress admin dashboard.
2. Click on the **Snapchat** tab.
3. On the **“Set up your accounts”** screen, locate the **Snapchat** card.
4. Click the **Connect** button on the Snapchat card.
5. Follow the authentication and authorization process to connect your Snapchat Business account.

**Expected Result:**

* After successful connection, the Snapchat Business card updates to show:

  * **Organization Name** linked to the connected Snapchat Business account.
  * **Ads Account** ID/name associated with the connected organization.
  * **Pixel ID** linked to the connected Snapchat Ads account.
  * A **green checkmark** indicating the connection status.


<img width="1158" height="628" alt="Screenshot 2025-08-12 at 6 51 46 PM" src="https://github.com/user-attachments/assets/a91d66b5-e172-4b65-b818-a815221282ff" />

---


### Option “Or, connect to a different Snapchat account” should disconnect the current account and allow connecting a new one.

**Preconditions:**


* WordPress.com account is connected.
* Snapchat Business account is already connected and displaying Organisation Name, Ads Account, and Pixel ID.

**Steps to Test:**


1. On the **“Set up your accounts”** screen, locate the **Snapchat Business** card showing the connected account details.
1. Click the **“Or, connect to a different Snapchat account”** option.
1. Follow the process to connect with a different Snapchat Business account.

**Expected Result:**

* The existing Snapchat Business account connection is **successfully disconnected**.
* The setup flow prompts the merchant to connect a **new Snapchat Business account**.
* Once the new connection is complete, the **Organization Name, Ads Account, and Pixel ID** update to reflect the newly connected account.

---



### Continue button should activate after connecting WordPress.com and Snapchat accounts, leading to success modal


**Steps to Test:**



1. On the **Set up your accounts** screen:

   * Connect the **WordPress.com** account and confirm the **green checkmark** appears with connected email.
   * Connect the **Snapchat Business** account and confirm the **green checkmark** appears with Organization Name, Ads Account, and Pixel ID.
2. Verify that the **Continue** button is now active.
3. Click the **Continue** button.

**Expected Result:**

* The **Continue** button is enabled only after both accounts (WordPress.com and Snapchat Business) show a connected status with green checkmarks.
* Clicking **Continue** navigates to the next screen.
* A modal appears stating **“You’ve successfully set up Snapchat for WooCommerce! 🎉”** confirming completion of the setup.


<img width="950" height="557" alt="Screenshot 2025-08-12 at 7 31 59 PM" src="https://github.com/user-attachments/assets/2d007f9c-4317-495f-9dbb-45f2217b9741" />


---

### Success modal should close when clicking 'X', the 'Close' button, or pressing the Escape key


**Steps to Test:**

1. When the success modal appears, click the **'X'** icon in the top corner of the modal.

   * Verify the modal closes.

2. Or click the **'Close'** button within the modal.

   * Verify the modal closes.

3. Or press the **Escape** key on the keyboard.

   * Verify the modal closes.

**Expected Result:**

* In all three cases (**'X' icon**, **'Close' button**, **Escape key**), the success modal closes and the user is returned to the main screen without breaking layout or losing expected state.

---






