You can add the AppCenter repository to an elementary OS 0.4 Loki system for testing. Bear in mind that adding this repository will not upgrade you to the latest version of AppCenter, so new AppCenter features like payments will not be available to you by adding this repo.

The following commands must be executed in Terminal and some of them require administrator privileges:

1. Get the repository key

        wget -qO - http://packages.elementary.io/key.asc | sudo apt-key add -

2. Get repository management tools, without pulling in Ubuntu packages like `unattended-upgrades`

        sudo apt update
        sudo apt install software-properties-common --no-install-recommends

3. Add the repository and update your software sources

        sudo add-apt-repository 'deb [arch=amd64] http://packages.elementary.io/appcenter xenial main'
        sudo apt update