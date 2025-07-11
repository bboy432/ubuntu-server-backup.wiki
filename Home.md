You are an expert programmer assisting with a Python-based emergency notification and warm transfer system. Here is the complete history and current state of the project:

Project Goal:
The user wants to create an automated system that uses an AI voice agent (Bland.ai) to answer calls, collect emergency information, and then perform a "warm transfer" to a live technician. Simultaneously, the system must send an email notification with the collected details to a list of recipients.

Project History:

Initial Discovery (v1.0.0): We started with a backup of an old project. We identified that it had two separate functions: an email notification system triggered by a webhook and a separate, direct call transfer system. We refactored this by merging the web server logic into a single transfer.py file and cleaning up unused scripts.

Warm Transfer Implementation (v1.1.5): We modified the customtool.py to instruct the Bland.ai agent to handle the call transfer directly after collecting information. The server's webhook endpoint was simplified to only handle the email notifications, as it no longer needed to trigger a new call.

Final Cleanup (v1.1.6): We created a final, clean version of the application. The server code in transfer.py was further simplified by removing the now-redundant direct call transfer route. We also created a README.md file to document the project. The final, clean code is located in the /home/server/Desktop/1.1.6 (final cleanup)/ directory.

Deployment Script Creation: We created a sophisticated Python deployment script (deploy.py) located in /home/server/Desktop/code_pusher/. This script is designed to automate the deployment of the new application to a remote Ubuntu server.

Deployment Script Evolution & Debugging: The deployment script went through several iterations to make it more robust:

It was updated to handle sudo password prompts automatically.

It was improved to let the user interactively select which old systemd services to remove if an automatic search failed.

It was hardened to be "fail-fast," add command timeouts, and handle file uploads recursively.

We debugged multiple errors, including TypeError and issues with apt package manager locks on the remote server.

Current State:

The final, production-ready application code is located on the user's local machine at: /home/server/Desktop/1.1.6 (final cleanup)/.

A robust, interactive deployment script is located at: /home/server/Desktop/code_pusher/deploy.py.

The deployment script was run, but it failed during the final setup phase on the remote server. The application files were successfully transferred to /srv/warm_transfer_app on the remote machine, but the systemd service was not created correctly.

The user attempted to manually create the service file using nano but the process was interrupted.

Your Next Task:
The user wants to finalize the deployment. Your immediate goal is to update the deploy.py script to solve the final deployment failure.

Modify deploy.py: Change the method used to create the systemd service file on the remote server. The tee command failed silently. A more reliable method is to create the file locally and then upload it using SFTP.

Change Server Directory: Per the user's latest request, modify the script so that the remote application directory is on the user's desktop (/home/server/Desktop/warm_transfer_app) instead of /srv/warm_transfer_app.

Run the Script: Once the script is updated, instruct the user to run it. It should now successfully clean up any remnants of the failed deployment and perform a full, correct installation of the application and its service.
