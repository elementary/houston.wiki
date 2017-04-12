1. Get the repository key

        wget -qO - https://packages.elementary.io/key.asc | sudo apt-key add -

2. Get repository management tools, without pulling in Ubuntu packages like `unattended-upgrades`

        sudo apt update
        sudo apt install software-properties-common --no-install-recommends

3. Add the repository and update your software sources

        sudo add-apt-repository 'deb [arch=amd64] https://packages.elementary.io/appcenter xenial main'
        sudo apt update