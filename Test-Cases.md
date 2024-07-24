## Main Page:
1. Verify the main page loads successfully.
1. Check that the main page displays three buttons: "Create New Wallet," "Recover Your Wallet," and "Import Wallet File."
1. Ensure "Create New Wallet" button is visible and clickable.
1. Ensure "Recover Your Wallet" button is visible and clickable.
1. Ensure "Import Wallet File" button is visible and clickable.

## Create New Wallet
1. Verify that clicking "Create New Wallet" navigates the user to the mnemonic phrase page.
1. Verify that the mnemonic phrase page loads successfully (no UI issues, errors, or latency).
1. Check that the page displays a 24-word mnemonic phrase in a numbered grid. All random.

#### Back
1. Verify the presence and correct functionality of a "Back" button.
1. Verify that clicking "Back" navigates the user back to the main page.
1. Ensure that no mnemonic phrase information is retained when returning to the main page.
#### Generate New Mnemonics
1. Verify the presence of a "Generate New Mnemonics" button.
1. Verify that clicking "Generate New Mnemonics" generates a new set of 24 words.
1. Ensure that the new mnemonic phrase differs from the previously generated one.
#### Copy to Clipboard
1. Verify the presence of a "Copy to Clipboard" button.
1. Verify that clicking "Copy to Clipboard" copies the 24-word mnemonic phrase to the clipboard.
1. Ensure that a success message is shown after copying.
1. Test that the copied mnemonic phrase can be pasted correctly into another application.
1. Test that the copied mnemonic phrase can be pasted correctly into the wallet app and successfully open the correct wallet.
#### Next step
1. Verify the presence and correct functionality of a "Next Step" button.
1. Verify that clicking "Next Step" navigates the user to the next appropriate page: Mnemonics confirmation step
1. Verify that the 24-word mnemonic phrase is carried over correctly to the next step.

### Edge Cases
1. Verify that reloading the mnemonic phrase page generates a new mnemonic phrase.
1. Ensure that user confirmation is required if the page is reloaded (to prevent accidental data loss).
1. Check behavior when the session expires while on the mnemonic phrase page.
1. Check behavior when the session expires while on the password setup page.
1. Ensure the user is redirected to the login/main page appropriately.
1. Verify behavior if clipboard permissions are denied.
1. Ensure an appropriate error message is displayed if clipboard access is not available.

### Usability and UI/UX
1. Test the above features across different browsers (Chrome, Firefox, Safari, Edge).
1. Ensure consistent behavior and appearance across browsers.
1. Verify that the mnemonic phrase page is responsive on different screen sizes.
1. Ensure all buttons and mnemonic words are accessible and readable on mobile devices.
1. Ensure that the UI elements (buttons, grid) are consistent with the overall app design.
1. Verify that button labels are clear and understandable.
1. Check that buttons are accessible via keyboard navigation.