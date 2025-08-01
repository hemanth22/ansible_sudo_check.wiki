Welcome to the ansible_sudo_check wiki!

### Ansible test logs

```logs
2025-08-01T02:06:11.1957443Z Current runner version: '2.327.1'
2025-08-01T02:06:11.1993101Z ##[group]Runner Image Provisioner
2025-08-01T02:06:11.1994334Z Hosted Compute Agent
2025-08-01T02:06:11.1995302Z Version: 20250711.363
2025-08-01T02:06:11.1996474Z Commit: 6785254374ce925a23743850c1cb91912ce5c14c
2025-08-01T02:06:11.1997660Z Build Date: 2025-07-11T20:04:25Z
2025-08-01T02:06:11.1998723Z ##[endgroup]
2025-08-01T02:06:11.1999635Z ##[group]Operating System
2025-08-01T02:06:11.2000563Z Ubuntu
2025-08-01T02:06:11.2001318Z 24.04.2
2025-08-01T02:06:11.2002554Z LTS
2025-08-01T02:06:11.2003330Z ##[endgroup]
2025-08-01T02:06:11.2004209Z ##[group]Runner Image
2025-08-01T02:06:11.2005378Z Image: ubuntu-24.04
2025-08-01T02:06:11.2006261Z Version: 20250728.1.0
2025-08-01T02:06:11.2008118Z Included Software: https://github.com/actions/runner-images/blob/ubuntu24/20250728.1/images/ubuntu/Ubuntu2404-Readme.md
2025-08-01T02:06:11.2010731Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu24%2F20250728.1
2025-08-01T02:06:11.2012807Z ##[endgroup]
2025-08-01T02:06:11.2014371Z ##[group]GITHUB_TOKEN Permissions
2025-08-01T02:06:11.2016992Z Contents: read
2025-08-01T02:06:11.2017847Z Metadata: read
2025-08-01T02:06:11.2018641Z ##[endgroup]
2025-08-01T02:06:11.2022705Z Secret source: Actions
2025-08-01T02:06:11.2024290Z Prepare workflow directory
2025-08-01T02:06:11.2506240Z Prepare all required actions
2025-08-01T02:06:11.2565136Z Getting action download info
2025-08-01T02:06:11.4546077Z ##[group]Download immutable action package 'actions/checkout@v4'
2025-08-01T02:06:11.4547099Z Version: 4.2.2
2025-08-01T02:06:11.4548094Z Digest: sha256:ccb2698953eaebd21c7bf6268a94f9c26518a7e38e27e0b83c1fe1ad049819b1
2025-08-01T02:06:11.4549364Z Source commit SHA: 11bd71901bbe5b1630ceea73d27597364c9af683
2025-08-01T02:06:11.4550096Z ##[endgroup]
2025-08-01T02:06:11.5399427Z ##[group]Download immutable action package 'actions/setup-python@v3'
2025-08-01T02:06:11.5400224Z Version: 3.1.4
2025-08-01T02:06:11.5400982Z Digest: sha256:c38760e8593fa88d59adc0ce68544ff9cd0355b44f44bcfe40b2d626bb6f1420
2025-08-01T02:06:11.5402337Z Source commit SHA: 3542bca2639a428e1796aaa6a2ffef0c0f575566
2025-08-01T02:06:11.5403077Z ##[endgroup]
2025-08-01T02:06:12.0711366Z Complete job name: build
2025-08-01T02:06:12.1635910Z ##[group]Run actions/checkout@v4
2025-08-01T02:06:12.1637056Z with:
2025-08-01T02:06:12.1637741Z   repository: hemanth22/ansible_sudo_check
2025-08-01T02:06:12.1638750Z   token: ***
2025-08-01T02:06:12.1639374Z   ssh-strict: true
2025-08-01T02:06:12.1640051Z   ssh-user: git
2025-08-01T02:06:12.1640696Z   persist-credentials: true
2025-08-01T02:06:12.1641390Z   clean: true
2025-08-01T02:06:12.1642304Z   sparse-checkout-cone-mode: true
2025-08-01T02:06:12.1643427Z   fetch-depth: 1
2025-08-01T02:06:12.1644438Z   fetch-tags: false
2025-08-01T02:06:12.1645460Z   show-progress: true
2025-08-01T02:06:12.1646513Z   lfs: false
2025-08-01T02:06:12.1647514Z   submodules: false
2025-08-01T02:06:12.1648569Z   set-safe-directory: true
2025-08-01T02:06:12.1650228Z ##[endgroup]
2025-08-01T02:06:12.3116053Z Syncing repository: hemanth22/ansible_sudo_check
2025-08-01T02:06:12.3118363Z ##[group]Getting Git version info
2025-08-01T02:06:12.3119506Z Working directory is '/home/runner/work/ansible_sudo_check/ansible_sudo_check'
2025-08-01T02:06:12.3121031Z [command]/usr/bin/git version
2025-08-01T02:06:12.4838698Z git version 2.50.1
2025-08-01T02:06:12.4865596Z ##[endgroup]
2025-08-01T02:06:12.4879976Z Temporarily overriding HOME='/home/runner/work/_temp/557e5161-8dcb-4e42-bb4a-fbae3249beb3' before making global git config changes
2025-08-01T02:06:12.4881946Z Adding repository directory to the temporary git global config as a safe directory
2025-08-01T02:06:12.4893710Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/ansible_sudo_check/ansible_sudo_check
2025-08-01T02:06:12.4930992Z Deleting the contents of '/home/runner/work/ansible_sudo_check/ansible_sudo_check'
2025-08-01T02:06:12.4935390Z ##[group]Initializing the repository
2025-08-01T02:06:12.4939529Z [command]/usr/bin/git init /home/runner/work/ansible_sudo_check/ansible_sudo_check
2025-08-01T02:06:12.4995409Z hint: Using 'master' as the name for the initial branch. This default branch name
2025-08-01T02:06:12.4997584Z hint: is subject to change. To configure the initial branch name to use in all
2025-08-01T02:06:12.4999012Z hint: of your new repositories, which will suppress this warning, call:
2025-08-01T02:06:12.4999907Z hint:
2025-08-01T02:06:12.5000621Z hint: 	git config --global init.defaultBranch <name>
2025-08-01T02:06:12.5001417Z hint:
2025-08-01T02:06:12.5002467Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2025-08-01T02:06:12.5004192Z hint: 'development'. The just-created branch can be renamed via this command:
2025-08-01T02:06:12.5005132Z hint:
2025-08-01T02:06:12.5005711Z hint: 	git branch -m <name>
2025-08-01T02:06:12.5006503Z hint:
2025-08-01T02:06:12.5007340Z hint: Disable this message with "git config set advice.defaultBranchName false"
2025-08-01T02:06:12.5009232Z Initialized empty Git repository in /home/runner/work/ansible_sudo_check/ansible_sudo_check/.git/
2025-08-01T02:06:12.5011513Z [command]/usr/bin/git remote add origin https://github.com/hemanth22/ansible_sudo_check
2025-08-01T02:06:12.5043173Z ##[endgroup]
2025-08-01T02:06:12.5044632Z ##[group]Disabling automatic garbage collection
2025-08-01T02:06:12.5046290Z [command]/usr/bin/git config --local gc.auto 0
2025-08-01T02:06:12.5076108Z ##[endgroup]
2025-08-01T02:06:12.5077474Z ##[group]Setting up auth
2025-08-01T02:06:12.5082298Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2025-08-01T02:06:12.5111965Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2025-08-01T02:06:12.5371140Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2025-08-01T02:06:12.5401875Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2025-08-01T02:06:12.5629223Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2025-08-01T02:06:12.5665474Z ##[endgroup]
2025-08-01T02:06:12.5666898Z ##[group]Fetching the repository
2025-08-01T02:06:12.5674276Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +0d872794142fa89383d65cc3b40b209d47c5f676:refs/remotes/origin/main
2025-08-01T02:06:12.7326710Z From https://github.com/hemanth22/ansible_sudo_check
2025-08-01T02:06:12.7328705Z  * [new ref]         0d872794142fa89383d65cc3b40b209d47c5f676 -> origin/main
2025-08-01T02:06:12.7354692Z ##[endgroup]
2025-08-01T02:06:12.7356309Z ##[group]Determining the checkout info
2025-08-01T02:06:12.7358068Z ##[endgroup]
2025-08-01T02:06:12.7361032Z [command]/usr/bin/git sparse-checkout disable
2025-08-01T02:06:12.7398793Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2025-08-01T02:06:12.7429949Z ##[group]Checking out the ref
2025-08-01T02:06:12.7433328Z [command]/usr/bin/git checkout --progress --force -B main refs/remotes/origin/main
2025-08-01T02:06:12.7476148Z Switched to a new branch 'main'
2025-08-01T02:06:12.7477950Z branch 'main' set up to track 'origin/main'.
2025-08-01T02:06:12.7485679Z ##[endgroup]
2025-08-01T02:06:12.7523177Z [command]/usr/bin/git log -1 --format=%H
2025-08-01T02:06:12.7546794Z 0d872794142fa89383d65cc3b40b209d47c5f676
2025-08-01T02:06:12.7778243Z ##[group]Run actions/setup-python@v3
2025-08-01T02:06:12.7779021Z with:
2025-08-01T02:06:12.7779598Z   python-version: 3.10
2025-08-01T02:06:12.7780393Z   token: ***
2025-08-01T02:06:12.7781018Z ##[endgroup]
2025-08-01T02:06:12.9001408Z Successfully setup CPython (3.10.18)
2025-08-01T02:06:12.9124122Z ##[group]Run python -m pip install --upgrade pip
2025-08-01T02:06:12.9125314Z [36;1mpython -m pip install --upgrade pip[0m
2025-08-01T02:06:12.9126140Z [36;1mpip install flake8 pytest ansible[0m
2025-08-01T02:06:12.9127107Z [36;1mif [ -f requirements.txt ]; then pip install -r requirements.txt; fi[0m
2025-08-01T02:06:12.9217165Z shell: /usr/bin/bash -e {0}
2025-08-01T02:06:12.9217866Z env:
2025-08-01T02:06:12.9218568Z   pythonLocation: /opt/hostedtoolcache/Python/3.10.18/x64
2025-08-01T02:06:12.9219522Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.10.18/x64/lib
2025-08-01T02:06:12.9220347Z ##[endgroup]
2025-08-01T02:06:15.2460048Z Requirement already satisfied: pip in /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages (25.1.1)
2025-08-01T02:06:15.3333140Z Collecting pip
2025-08-01T02:06:15.3697111Z   Downloading pip-25.2-py3-none-any.whl.metadata (4.7 kB)
2025-08-01T02:06:15.3783373Z Downloading pip-25.2-py3-none-any.whl (1.8 MB)
2025-08-01T02:06:15.4185588Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.8/1.8 MB 59.9 MB/s eta 0:00:00
2025-08-01T02:06:15.4588720Z Installing collected packages: pip
2025-08-01T02:06:15.4589802Z   Attempting uninstall: pip
2025-08-01T02:06:15.4596198Z     Found existing installation: pip 25.1.1
2025-08-01T02:06:15.5144286Z     Uninstalling pip-25.1.1:
2025-08-01T02:06:15.5209450Z       Successfully uninstalled pip-25.1.1
2025-08-01T02:06:16.3185856Z Successfully installed pip-25.2
2025-08-01T02:06:16.8908100Z Collecting flake8
2025-08-01T02:06:16.9241496Z   Downloading flake8-7.3.0-py2.py3-none-any.whl.metadata (3.8 kB)
2025-08-01T02:06:16.9729683Z Collecting pytest
2025-08-01T02:06:16.9775116Z   Downloading pytest-8.4.1-py3-none-any.whl.metadata (7.7 kB)
2025-08-01T02:06:17.0394622Z Collecting ansible
2025-08-01T02:06:17.0436035Z   Downloading ansible-10.7.0-py3-none-any.whl.metadata (8.0 kB)
2025-08-01T02:06:17.0569881Z Collecting mccabe<0.8.0,>=0.7.0 (from flake8)
2025-08-01T02:06:17.0605212Z   Downloading mccabe-0.7.0-py2.py3-none-any.whl.metadata (5.0 kB)
2025-08-01T02:06:17.0756616Z Collecting pycodestyle<2.15.0,>=2.14.0 (from flake8)
2025-08-01T02:06:17.0792193Z   Downloading pycodestyle-2.14.0-py2.py3-none-any.whl.metadata (4.5 kB)
2025-08-01T02:06:17.0964045Z Collecting pyflakes<3.5.0,>=3.4.0 (from flake8)
2025-08-01T02:06:17.1007441Z   Downloading pyflakes-3.4.0-py2.py3-none-any.whl.metadata (3.5 kB)
2025-08-01T02:06:17.1173118Z Collecting exceptiongroup>=1 (from pytest)
2025-08-01T02:06:17.1219585Z   Downloading exceptiongroup-1.3.0-py3-none-any.whl.metadata (6.7 kB)
2025-08-01T02:06:17.1336162Z Collecting iniconfig>=1 (from pytest)
2025-08-01T02:06:17.1372483Z   Downloading iniconfig-2.1.0-py3-none-any.whl.metadata (2.7 kB)
2025-08-01T02:06:17.1563339Z Collecting packaging>=20 (from pytest)
2025-08-01T02:06:17.1599637Z   Downloading packaging-25.0-py3-none-any.whl.metadata (3.3 kB)
2025-08-01T02:06:17.1743211Z Collecting pluggy<2,>=1.5 (from pytest)
2025-08-01T02:06:17.1778668Z   Downloading pluggy-1.6.0-py3-none-any.whl.metadata (4.8 kB)
2025-08-01T02:06:17.2029745Z Collecting pygments>=2.7.2 (from pytest)
2025-08-01T02:06:17.2072688Z   Downloading pygments-2.19.2-py3-none-any.whl.metadata (2.5 kB)
2025-08-01T02:06:17.2299315Z Collecting tomli>=1 (from pytest)
2025-08-01T02:06:17.2336470Z   Downloading tomli-2.2.1-py3-none-any.whl.metadata (10 kB)
2025-08-01T02:06:17.2848062Z Collecting ansible-core~=2.17.7 (from ansible)
2025-08-01T02:06:17.2885903Z   Downloading ansible_core-2.17.13-py3-none-any.whl.metadata (7.0 kB)
2025-08-01T02:06:17.3078207Z Collecting jinja2>=3.0.0 (from ansible-core~=2.17.7->ansible)
2025-08-01T02:06:17.3116707Z   Downloading jinja2-3.1.6-py3-none-any.whl.metadata (2.9 kB)
2025-08-01T02:06:17.3569867Z Collecting PyYAML>=5.1 (from ansible-core~=2.17.7->ansible)
2025-08-01T02:06:17.3613168Z   Downloading PyYAML-6.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (2.1 kB)
2025-08-01T02:06:17.5712699Z Collecting cryptography (from ansible-core~=2.17.7->ansible)
2025-08-01T02:06:17.5786743Z   Downloading cryptography-45.0.5-cp37-abi3-manylinux_2_34_x86_64.whl.metadata (5.7 kB)
2025-08-01T02:06:17.6016900Z Collecting resolvelib<1.1.0,>=0.5.3 (from ansible-core~=2.17.7->ansible)
2025-08-01T02:06:17.6055000Z   Downloading resolvelib-1.0.1-py2.py3-none-any.whl.metadata (4.0 kB)
2025-08-01T02:06:17.6313425Z Collecting typing-extensions>=4.6.0 (from exceptiongroup>=1->pytest)
2025-08-01T02:06:17.6348638Z   Downloading typing_extensions-4.14.1-py3-none-any.whl.metadata (3.0 kB)
2025-08-01T02:06:17.6953473Z Collecting MarkupSafe>=2.0 (from jinja2>=3.0.0->ansible-core~=2.17.7->ansible)
2025-08-01T02:06:17.6993282Z   Downloading MarkupSafe-3.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (4.0 kB)
2025-08-01T02:06:17.8530348Z Collecting cffi>=1.14 (from cryptography->ansible-core~=2.17.7->ansible)
2025-08-01T02:06:17.8570867Z   Downloading cffi-1.17.1-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (1.5 kB)
2025-08-01T02:06:17.8814424Z Collecting pycparser (from cffi>=1.14->cryptography->ansible-core~=2.17.7->ansible)
2025-08-01T02:06:17.8854648Z   Downloading pycparser-2.22-py3-none-any.whl.metadata (943 bytes)
2025-08-01T02:06:17.8931492Z Downloading flake8-7.3.0-py2.py3-none-any.whl (57 kB)
2025-08-01T02:06:17.9010678Z Downloading mccabe-0.7.0-py2.py3-none-any.whl (7.3 kB)
2025-08-01T02:06:17.9076873Z Downloading pycodestyle-2.14.0-py2.py3-none-any.whl (31 kB)
2025-08-01T02:06:17.9133364Z Downloading pyflakes-3.4.0-py2.py3-none-any.whl (63 kB)
2025-08-01T02:06:17.9191254Z Downloading pytest-8.4.1-py3-none-any.whl (365 kB)
2025-08-01T02:06:17.9269871Z Downloading pluggy-1.6.0-py3-none-any.whl (20 kB)
2025-08-01T02:06:17.9327997Z Downloading ansible-10.7.0-py3-none-any.whl (51.6 MB)
2025-08-01T02:06:18.1325339Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 51.6/51.6 MB 261.3 MB/s  0:00:00
2025-08-01T02:06:18.1375378Z Downloading ansible_core-2.17.13-py3-none-any.whl (2.2 MB)
2025-08-01T02:06:18.1512517Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.2/2.2 MB 186.1 MB/s  0:00:00
2025-08-01T02:06:18.1551154Z Downloading resolvelib-1.0.1-py2.py3-none-any.whl (17 kB)
2025-08-01T02:06:18.1611545Z Downloading exceptiongroup-1.3.0-py3-none-any.whl (16 kB)
2025-08-01T02:06:18.1667264Z Downloading iniconfig-2.1.0-py3-none-any.whl (6.0 kB)
2025-08-01T02:06:18.1726877Z Downloading jinja2-3.1.6-py3-none-any.whl (134 kB)
2025-08-01T02:06:18.1787069Z Downloading MarkupSafe-3.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (20 kB)
2025-08-01T02:06:18.1841017Z Downloading packaging-25.0-py3-none-any.whl (66 kB)
2025-08-01T02:06:18.1904772Z Downloading pygments-2.19.2-py3-none-any.whl (1.2 MB)
2025-08-01T02:06:18.1995471Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.2/1.2 MB 157.3 MB/s  0:00:00
2025-08-01T02:06:18.2036544Z Downloading PyYAML-6.0.2-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (751 kB)
2025-08-01T02:06:18.2104866Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 751.2/751.2 kB 115.2 MB/s  0:00:00
2025-08-01T02:06:18.2142219Z Downloading tomli-2.2.1-py3-none-any.whl (14 kB)
2025-08-01T02:06:18.2200273Z Downloading typing_extensions-4.14.1-py3-none-any.whl (43 kB)
2025-08-01T02:06:18.2263599Z Downloading cryptography-45.0.5-cp37-abi3-manylinux_2_34_x86_64.whl (4.4 MB)
2025-08-01T02:06:18.2473052Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 4.4/4.4 MB 230.5 MB/s  0:00:00
2025-08-01T02:06:18.2516307Z Downloading cffi-1.17.1-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (446 kB)
2025-08-01T02:06:18.2592851Z Downloading pycparser-2.22-py3-none-any.whl (117 kB)
2025-08-01T02:06:18.6717835Z Installing collected packages: resolvelib, typing-extensions, tomli, PyYAML, pygments, pyflakes, pycparser, pycodestyle, pluggy, packaging, mccabe, MarkupSafe, iniconfig, jinja2, flake8, exceptiongroup, cffi, pytest, cryptography, ansible-core, ansible
2025-08-01T02:06:41.5652198Z 
2025-08-01T02:06:41.5696860Z Successfully installed MarkupSafe-3.0.2 PyYAML-6.0.2 ansible-10.7.0 ansible-core-2.17.13 cffi-1.17.1 cryptography-45.0.5 exceptiongroup-1.3.0 flake8-7.3.0 iniconfig-2.1.0 jinja2-3.1.6 mccabe-0.7.0 packaging-25.0 pluggy-1.6.0 pycodestyle-2.14.0 pycparser-2.22 pyflakes-3.4.0 pygments-2.19.2 pytest-8.4.1 resolvelib-1.0.1 tomli-2.2.1 typing-extensions-4.14.1
2025-08-01T02:06:41.7059836Z ##[group]Run ansible-playbook -vvvvv sudo_check.yaml
2025-08-01T02:06:41.7060231Z [36;1mansible-playbook -vvvvv sudo_check.yaml[0m
2025-08-01T02:06:41.7090487Z shell: /usr/bin/bash -e {0}
2025-08-01T02:06:41.7090719Z env:
2025-08-01T02:06:41.7090960Z   pythonLocation: /opt/hostedtoolcache/Python/3.10.18/x64
2025-08-01T02:06:41.7091343Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.10.18/x64/lib
2025-08-01T02:06:41.7091835Z ##[endgroup]
2025-08-01T02:06:42.4284707Z [WARNING]: No inventory was parsed, only implicit localhost is available
2025-08-01T02:06:42.4312992Z [WARNING]: provided hosts list is empty, only localhost is available. Note that
2025-08-01T02:06:42.4314209Z the implicit localhost does not match 'all'
2025-08-01T02:06:42.7900194Z ansible-playbook [core 2.17.13]
2025-08-01T02:06:42.7900752Z   config file = None
2025-08-01T02:06:42.7901958Z   configured module search path = ['/home/runner/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
2025-08-01T02:06:42.7903493Z   ansible python module location = /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible
2025-08-01T02:06:42.7904431Z   ansible collection location = /home/runner/.ansible/collections:/usr/share/ansible/collections
2025-08-01T02:06:42.7905233Z   executable location = /opt/hostedtoolcache/Python/3.10.18/x64/bin/ansible-playbook
2025-08-01T02:06:42.7906082Z   python version = 3.10.18 (main, Jun  4 2025, 04:04:42) [GCC 13.3.0] (/opt/hostedtoolcache/Python/3.10.18/x64/bin/python)
2025-08-01T02:06:42.7906686Z   jinja version = 3.1.6
2025-08-01T02:06:42.7906960Z   libyaml = True
2025-08-01T02:06:42.7907228Z No config file found; using defaults
2025-08-01T02:06:42.7907578Z setting up inventory plugins
2025-08-01T02:06:42.7907905Z Loading collection ansible.builtin from 
2025-08-01T02:06:42.7908488Z host_list declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T02:06:42.7909270Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T02:06:42.7910034Z script declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T02:06:42.7910781Z auto declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T02:06:42.7911512Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T02:06:42.7912500Z yaml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T02:06:42.7913237Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T02:06:42.7913971Z ini declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T02:06:42.7914701Z Skipping due to inventory source not existing or not being readable by the current user
2025-08-01T02:06:42.7915426Z toml declined parsing /etc/ansible/hosts as it did not pass its verify_file() method
2025-08-01T02:06:42.7916569Z Loading callback plugin default of type stdout, v2.0 from /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/plugins/callback/default.py
2025-08-01T02:06:42.7917329Z Attempting to use 'default' callback.
2025-08-01T02:06:42.7917669Z Skipping callback 'default', as we already have a stdout callback.
2025-08-01T02:06:42.7918005Z Attempting to use 'junit' callback.
2025-08-01T02:06:42.7918241Z Attempting to use 'minimal' callback.
2025-08-01T02:06:42.7918550Z Skipping callback 'minimal', as we already have a stdout callback.
2025-08-01T02:06:42.7918863Z Attempting to use 'oneline' callback.
2025-08-01T02:06:42.7919168Z Skipping callback 'oneline', as we already have a stdout callback.
2025-08-01T02:06:42.7919479Z Attempting to use 'tree' callback.
2025-08-01T02:06:42.7919632Z 
2025-08-01T02:06:42.7919794Z PLAYBOOK: sudo_check.yaml ******************************************************
2025-08-01T02:06:42.7920129Z Positional arguments: sudo_check.yaml
2025-08-01T02:06:42.7920628Z verbosity: 5
2025-08-01T02:06:42.7920979Z connection: ssh
2025-08-01T02:06:42.7921158Z become_method: sudo
2025-08-01T02:06:42.7921334Z tags: ('all',)
2025-08-01T02:06:42.7921511Z inventory: ('/etc/ansible/hosts',)
2025-08-01T02:06:42.7988459Z forks: 5
2025-08-01T02:06:42.7988882Z 1 plays in sudo_check.yaml
2025-08-01T02:06:42.7989108Z 
2025-08-01T02:06:42.7989408Z PLAY [Force sudo -l to succeed or fail the play] *******************************
2025-08-01T02:06:42.7989830Z 
2025-08-01T02:06:42.7990050Z TASK [Gathering Facts] *********************************************************
2025-08-01T02:06:42.7990784Z task path: /home/runner/work/ansible_sudo_check/ansible_sudo_check/sudo_check.yaml:1
2025-08-01T02:06:43.0327274Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T02:06:43.0327890Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:43.0330009Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754014002.8010614-2131-240240262970682 `" && echo ansible-tmp-1754014002.8010614-2131-240240262970682="` echo /home/runner/.ansible/tmp/ansible-tmp-1754014002.8010614-2131-240240262970682 `" ) && sleep 0'
2025-08-01T02:06:43.0331973Z Including module_utils file ansible/__init__.py
2025-08-01T02:06:43.0332374Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T02:06:43.0332792Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T02:06:43.0333192Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T02:06:43.0333835Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T02:06:43.0334549Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T02:06:43.0335294Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T02:06:43.0336147Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T02:06:43.0336898Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T02:06:43.0337731Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T02:06:43.0338538Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T02:06:43.0339319Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T02:06:43.0340027Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T02:06:43.0340510Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T02:06:43.0341121Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T02:06:43.0341821Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T02:06:43.0342314Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T02:06:43.0342958Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T02:06:43.0343405Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T02:06:43.0343833Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T02:06:43.0344248Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T02:06:43.0344662Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T02:06:43.0345050Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T02:06:43.0345480Z Including module_utils file ansible/module_utils/facts/ansible_collector.py
2025-08-01T02:06:43.0345931Z Including module_utils file ansible/module_utils/compat/typing.py
2025-08-01T02:06:43.0346351Z Including module_utils file ansible/module_utils/facts/__init__.py
2025-08-01T02:06:43.0346762Z Including module_utils file ansible/module_utils/facts/collector.py
2025-08-01T02:06:43.0347180Z Including module_utils file ansible/module_utils/facts/compat.py
2025-08-01T02:06:43.0347626Z Including module_utils file ansible/module_utils/facts/default_collectors.py
2025-08-01T02:06:43.0348355Z Including module_utils file ansible/module_utils/facts/hardware/aix.py
2025-08-01T02:06:43.0348958Z Including module_utils file ansible/module_utils/facts/hardware/__init__.py
2025-08-01T02:06:43.0349423Z Including module_utils file ansible/module_utils/facts/hardware/base.py
2025-08-01T02:06:43.0349880Z Including module_utils file ansible/module_utils/facts/hardware/darwin.py
2025-08-01T02:06:43.0350347Z Including module_utils file ansible/module_utils/facts/hardware/dragonfly.py
2025-08-01T02:06:43.0350817Z Including module_utils file ansible/module_utils/facts/hardware/freebsd.py
2025-08-01T02:06:43.0351283Z Including module_utils file ansible/module_utils/facts/hardware/hpux.py
2025-08-01T02:06:43.0352042Z Including module_utils file ansible/module_utils/facts/hardware/hurd.py
2025-08-01T02:06:43.0352503Z Including module_utils file ansible/module_utils/facts/hardware/linux.py
2025-08-01T02:06:43.0352952Z Including module_utils file ansible/module_utils/facts/hardware/netbsd.py
2025-08-01T02:06:43.0353627Z Including module_utils file ansible/module_utils/facts/hardware/openbsd.py
2025-08-01T02:06:43.0354105Z Including module_utils file ansible/module_utils/facts/hardware/sunos.py
2025-08-01T02:06:43.0354542Z Including module_utils file ansible/module_utils/facts/namespace.py
2025-08-01T02:06:43.0354979Z Including module_utils file ansible/module_utils/facts/network/aix.py
2025-08-01T02:06:43.0355431Z Including module_utils file ansible/module_utils/facts/network/__init__.py
2025-08-01T02:06:43.0355889Z Including module_utils file ansible/module_utils/facts/network/base.py
2025-08-01T02:06:43.0356327Z Including module_utils file ansible/module_utils/facts/network/darwin.py
2025-08-01T02:06:43.0356793Z Including module_utils file ansible/module_utils/facts/network/dragonfly.py
2025-08-01T02:06:43.0357255Z Including module_utils file ansible/module_utils/facts/network/fc_wwn.py
2025-08-01T02:06:43.0357700Z Including module_utils file ansible/module_utils/facts/network/freebsd.py
2025-08-01T02:06:43.0358175Z Including module_utils file ansible/module_utils/facts/network/generic_bsd.py
2025-08-01T02:06:43.0358635Z Including module_utils file ansible/module_utils/facts/network/hpux.py
2025-08-01T02:06:43.0359070Z Including module_utils file ansible/module_utils/facts/network/hurd.py
2025-08-01T02:06:43.0359498Z Including module_utils file ansible/module_utils/facts/network/iscsi.py
2025-08-01T02:06:43.0359938Z Including module_utils file ansible/module_utils/facts/network/linux.py
2025-08-01T02:06:43.0360379Z Including module_utils file ansible/module_utils/facts/network/netbsd.py
2025-08-01T02:06:43.0360809Z Including module_utils file ansible/module_utils/facts/network/nvme.py
2025-08-01T02:06:43.0361253Z Including module_utils file ansible/module_utils/facts/network/openbsd.py
2025-08-01T02:06:43.0361887Z Including module_utils file ansible/module_utils/facts/network/sunos.py
2025-08-01T02:06:43.0362326Z Including module_utils file ansible/module_utils/facts/other/facter.py
2025-08-01T02:06:43.0362771Z Including module_utils file ansible/module_utils/facts/other/__init__.py
2025-08-01T02:06:43.0363210Z Including module_utils file ansible/module_utils/facts/other/ohai.py
2025-08-01T02:06:43.0363635Z Including module_utils file ansible/module_utils/facts/sysctl.py
2025-08-01T02:06:43.0364247Z Including module_utils file ansible/module_utils/facts/system/apparmor.py
2025-08-01T02:06:43.0364800Z Including module_utils file ansible/module_utils/facts/system/__init__.py
2025-08-01T02:06:43.0365258Z Including module_utils file ansible/module_utils/facts/system/caps.py
2025-08-01T02:06:43.0365687Z Including module_utils file ansible/module_utils/facts/system/chroot.py
2025-08-01T02:06:43.0366130Z Including module_utils file ansible/module_utils/facts/system/cmdline.py
2025-08-01T02:06:43.0366576Z Including module_utils file ansible/module_utils/facts/system/date_time.py
2025-08-01T02:06:43.0367021Z Including module_utils file ansible/module_utils/compat/datetime.py
2025-08-01T02:06:43.0367480Z Including module_utils file ansible/module_utils/facts/system/distribution.py
2025-08-01T02:06:43.0368202Z Including module_utils file ansible/module_utils/facts/system/dns.py
2025-08-01T02:06:43.0368631Z Including module_utils file ansible/module_utils/facts/system/env.py
2025-08-01T02:06:43.0369056Z Including module_utils file ansible/module_utils/facts/system/fips.py
2025-08-01T02:06:43.0369499Z Including module_utils file ansible/module_utils/facts/system/loadavg.py
2025-08-01T02:06:43.0369943Z Including module_utils file ansible/module_utils/facts/system/local.py
2025-08-01T02:06:43.0370372Z Including module_utils file ansible/module_utils/facts/system/lsb.py
2025-08-01T02:06:43.0370821Z Including module_utils file ansible/module_utils/facts/system/pkg_mgr.py
2025-08-01T02:06:43.0371398Z Including module_utils file ansible/module_utils/facts/system/platform.py
2025-08-01T02:06:43.0372109Z Including module_utils file ansible/module_utils/facts/system/python.py
2025-08-01T02:06:43.0372560Z Including module_utils file ansible/module_utils/facts/system/selinux.py
2025-08-01T02:06:43.0373050Z Including module_utils file ansible/module_utils/facts/system/service_mgr.py
2025-08-01T02:06:43.0373512Z Including module_utils file ansible/module_utils/compat/version.py
2025-08-01T02:06:43.0373970Z Including module_utils file ansible/module_utils/facts/system/ssh_pub_keys.py
2025-08-01T02:06:43.0374433Z Including module_utils file ansible/module_utils/facts/system/user.py
2025-08-01T02:06:43.0374996Z Including module_utils file ansible/module_utils/facts/timeout.py
2025-08-01T02:06:43.0375457Z Including module_utils file ansible/module_utils/facts/utils.py
2025-08-01T02:06:43.0375877Z Including module_utils file ansible/module_utils/facts/virtual/base.py
2025-08-01T02:06:43.0376334Z Including module_utils file ansible/module_utils/facts/virtual/__init__.py
2025-08-01T02:06:43.0376808Z Including module_utils file ansible/module_utils/facts/virtual/dragonfly.py
2025-08-01T02:06:43.0377278Z Including module_utils file ansible/module_utils/facts/virtual/freebsd.py
2025-08-01T02:06:43.0377743Z Including module_utils file ansible/module_utils/facts/virtual/hpux.py
2025-08-01T02:06:43.0378180Z Including module_utils file ansible/module_utils/facts/virtual/linux.py
2025-08-01T02:06:43.0378633Z Including module_utils file ansible/module_utils/facts/virtual/netbsd.py
2025-08-01T02:06:43.0379082Z Including module_utils file ansible/module_utils/facts/virtual/openbsd.py
2025-08-01T02:06:43.0379538Z Including module_utils file ansible/module_utils/facts/virtual/sunos.py
2025-08-01T02:06:43.0379988Z Including module_utils file ansible/module_utils/facts/virtual/sysctl.py
2025-08-01T02:06:43.0380432Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T02:06:43.0380879Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T02:06:43.0381293Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T02:06:43.0382602Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T02:06:43.0383230Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/setup.py
2025-08-01T02:06:43.0384234Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpgdk1iee1 TO /home/runner/.ansible/tmp/ansible-tmp-1754014002.8010614-2131-240240262970682/AnsiballZ_setup.py
2025-08-01T02:06:43.0385728Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014002.8010614-2131-240240262970682/ /home/runner/.ansible/tmp/ansible-tmp-1754014002.8010614-2131-240240262970682/AnsiballZ_setup.py && sleep 0'
2025-08-01T02:06:44.3050776Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014002.8010614-2131-240240262970682/AnsiballZ_setup.py && sleep 0'
2025-08-01T02:06:44.3052209Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754014002.8010614-2131-240240262970682/ > /dev/null 2>&1 && sleep 0'
2025-08-01T02:06:44.3053101Z ok: [localhost]
2025-08-01T02:06:44.3053225Z 
2025-08-01T02:06:44.3053545Z TASK [Get the hostname] ********************************************************
2025-08-01T02:06:44.3054046Z task path: /home/runner/work/ansible_sudo_check/ansible_sudo_check/sudo_check.yaml:8
2025-08-01T02:06:44.5969100Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T02:06:44.5969633Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:44.5971438Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754014004.3159328-2236-234257954273707 `" && echo ansible-tmp-1754014004.3159328-2236-234257954273707="` echo /home/runner/.ansible/tmp/ansible-tmp-1754014004.3159328-2236-234257954273707 `" ) && sleep 0'
2025-08-01T02:06:44.5974536Z Including module_utils file ansible/__init__.py
2025-08-01T02:06:44.5975058Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T02:06:44.5975603Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T02:06:44.5976176Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T02:06:44.5976718Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T02:06:44.5977319Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T02:06:44.5977926Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T02:06:44.5978541Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T02:06:44.5979150Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T02:06:44.5979738Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T02:06:44.5980349Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T02:06:44.5980913Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T02:06:44.5981365Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T02:06:44.5982151Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T02:06:44.5982656Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T02:06:44.5983149Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T02:06:44.5983636Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T02:06:44.5984098Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T02:06:44.5984544Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T02:06:44.5984987Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T02:06:44.5985425Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T02:06:44.5985855Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T02:06:44.5986270Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T02:06:44.5986703Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T02:06:44.5987181Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T02:06:44.5987616Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T02:06:44.5988041Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T02:06:44.5988664Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T02:06:44.5989730Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmp7xgxp4hz TO /home/runner/.ansible/tmp/ansible-tmp-1754014004.3159328-2236-234257954273707/AnsiballZ_command.py
2025-08-01T02:06:44.5991187Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014004.3159328-2236-234257954273707/ /home/runner/.ansible/tmp/ansible-tmp-1754014004.3159328-2236-234257954273707/AnsiballZ_command.py && sleep 0'
2025-08-01T02:06:44.5993927Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014004.3159328-2236-234257954273707/AnsiballZ_command.py && sleep 0'
2025-08-01T02:06:44.5995169Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754014004.3159328-2236-234257954273707/ > /dev/null 2>&1 && sleep 0'
2025-08-01T02:06:44.5995729Z changed: [localhost] => {
2025-08-01T02:06:44.5995937Z     "changed": true,
2025-08-01T02:06:44.5996136Z     "cmd": "hostname",
2025-08-01T02:06:44.5996325Z     "delta": "0:00:00.003601",
2025-08-01T02:06:44.5996543Z     "end": "2025-08-01 02:06:44.570970",
2025-08-01T02:06:44.5996781Z     "invocation": {
2025-08-01T02:06:44.5996958Z         "module_args": {
2025-08-01T02:06:44.5997166Z             "_raw_params": "hostname",
2025-08-01T02:06:44.5997398Z             "_uses_shell": true,
2025-08-01T02:06:44.5997608Z             "argv": null,
2025-08-01T02:06:44.5997792Z             "chdir": null,
2025-08-01T02:06:44.5997989Z             "creates": null,
2025-08-01T02:06:44.5998195Z             "executable": null,
2025-08-01T02:06:44.5998421Z             "expand_argument_vars": true,
2025-08-01T02:06:44.5998669Z             "removes": null,
2025-08-01T02:06:44.5998861Z             "stdin": null,
2025-08-01T02:06:44.5999064Z             "stdin_add_newline": true,
2025-08-01T02:06:44.5999297Z             "strip_empty_ends": true
2025-08-01T02:06:44.5999516Z         }
2025-08-01T02:06:44.5999657Z     },
2025-08-01T02:06:44.5999807Z     "msg": "",
2025-08-01T02:06:44.5999967Z     "rc": 0,
2025-08-01T02:06:44.6000143Z     "start": "2025-08-01 02:06:44.567369",
2025-08-01T02:06:44.6000364Z     "stderr": "",
2025-08-01T02:06:44.6000545Z     "stderr_lines": [],
2025-08-01T02:06:44.6000752Z     "stdout": "pkrvmjbmru5nbw0",
2025-08-01T02:06:44.6000966Z     "stdout_lines": [
2025-08-01T02:06:44.6001157Z         "pkrvmjbmru5nbw0"
2025-08-01T02:06:44.6001340Z     ]
2025-08-01T02:06:44.6001499Z }
2025-08-01T02:06:44.6001582Z 
2025-08-01T02:06:44.6001954Z TASK [Run sudo -l with timeout and enforce success] ****************************
2025-08-01T02:06:44.6002481Z task path: /home/runner/work/ansible_sudo_check/ansible_sudo_check/sudo_check.yaml:12
2025-08-01T02:06:50.3178225Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T02:06:50.3180800Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:50.3183061Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854 `" && echo ansible-tmp-1754014004.6073842-2263-128852790072854="` echo /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854 `" ) && sleep 0'
2025-08-01T02:06:50.3185575Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/command.py
2025-08-01T02:06:50.3187325Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpv0mq4q3w TO /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854/AnsiballZ_command.py
2025-08-01T02:06:50.3188719Z Including module_utils file ansible/__init__.py
2025-08-01T02:06:50.3189345Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T02:06:50.3190012Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T02:06:50.3190656Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T02:06:50.3191352Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T02:06:50.3192484Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T02:06:50.3193235Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T02:06:50.3193955Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T02:06:50.3194674Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T02:06:50.3195436Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T02:06:50.3196214Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T02:06:50.3197532Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T02:06:50.3198285Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T02:06:50.3199064Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T02:06:50.3199792Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T02:06:50.3200603Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T02:06:50.3201401Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T02:06:50.3202359Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T02:06:50.3203117Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T02:06:50.3203857Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T02:06:50.3204594Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T02:06:50.3205332Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T02:06:50.3206119Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T02:06:50.3206873Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T02:06:50.3207665Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T02:06:50.3208398Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T02:06:50.3209098Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T02:06:50.3210513Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmppy5k0dxv TO /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854/async_wrapper.py
2025-08-01T02:06:50.3213637Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854/ /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854/AnsiballZ_command.py /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854/async_wrapper.py && sleep 0'
2025-08-01T02:06:50.3217371Z <127.0.0.1> EXEC /bin/sh -c 'ANSIBLE_ASYNC_DIR='"'"'~/.ansible_async'"'"' /opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854/async_wrapper.py j917614850547 5 /home/runner/.ansible/tmp/ansible-tmp-1754014004.6073842-2263-128852790072854/AnsiballZ_command.py _ && sleep 0'
2025-08-01T02:06:50.3219658Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:50.3220204Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:50.3222487Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718 `" && echo ansible-tmp-1754014009.9149382-2263-210513933634718="` echo /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718 `" ) && sleep 0'
2025-08-01T02:06:50.3224672Z Including module_utils file ansible/__init__.py
2025-08-01T02:06:50.3225296Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T02:06:50.3225958Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T02:06:50.3226612Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T02:06:50.3227290Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T02:06:50.3228039Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T02:06:50.3228784Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T02:06:50.3229514Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T02:06:50.3230237Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T02:06:50.3230990Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T02:06:50.3232155Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T02:06:50.3233358Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T02:06:50.3234333Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T02:06:50.3235135Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T02:06:50.3235969Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T02:06:50.3236795Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T02:06:50.3237606Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T02:06:50.3238383Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T02:06:50.3239129Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T02:06:50.3239866Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T02:06:50.3240610Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T02:06:50.3241335Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T02:06:50.3242209Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T02:06:50.3242940Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T02:06:50.3243736Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T02:06:50.3244481Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T02:06:50.3245208Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T02:06:50.3246294Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/async_status.py
2025-08-01T02:06:50.3248112Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpjm50dxu6 TO /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/AnsiballZ_async_status.py
2025-08-01T02:06:50.3250603Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/ /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/AnsiballZ_async_status.py && sleep 0'
2025-08-01T02:06:50.3253265Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/AnsiballZ_async_status.py && sleep 0'
2025-08-01T02:06:50.3254572Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:50.3255458Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/async_status.py
2025-08-01T02:06:50.3257126Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpyq1pq6aa TO /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/AnsiballZ_async_status.py
2025-08-01T02:06:50.3259411Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/ /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/AnsiballZ_async_status.py && sleep 0'
2025-08-01T02:06:50.3261984Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/AnsiballZ_async_status.py && sleep 0'
2025-08-01T02:06:50.3263714Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754014009.9149382-2263-210513933634718/ > /dev/null 2>&1 && sleep 0'
2025-08-01T02:06:50.3264655Z ASYNC OK on localhost: jid=j917614850547.2282
2025-08-01T02:06:50.3272994Z changed: [localhost] => {
2025-08-01T02:06:50.3273404Z     "ansible_job_id": "j917614850547.2282",
2025-08-01T02:06:50.3273817Z     "changed": true,
2025-08-01T02:06:50.3274120Z     "cmd": "sudo -l",
2025-08-01T02:06:50.3274436Z     "delta": "0:00:00.009492",
2025-08-01T02:06:50.3274785Z     "end": "2025-08-01 02:06:45.063692",
2025-08-01T02:06:50.3275175Z     "finished": 1,
2025-08-01T02:06:50.3275465Z     "invocation": {
2025-08-01T02:06:50.3275768Z         "module_args": {
2025-08-01T02:06:50.3276645Z             "_raw_params": "sudo -l",
2025-08-01T02:06:50.3277059Z             "_uses_shell": true,
2025-08-01T02:06:50.3277302Z             "argv": null,
2025-08-01T02:06:50.3277511Z             "chdir": null,
2025-08-01T02:06:50.3277722Z             "creates": null,
2025-08-01T02:06:50.3277938Z             "executable": null,
2025-08-01T02:06:50.3278201Z             "expand_argument_vars": true,
2025-08-01T02:06:50.3278457Z             "removes": null,
2025-08-01T02:06:50.3278670Z             "stdin": null,
2025-08-01T02:06:50.3278952Z             "stdin_add_newline": true,
2025-08-01T02:06:50.3279362Z             "strip_empty_ends": true
2025-08-01T02:06:50.3279728Z         }
2025-08-01T02:06:50.3279964Z     },
2025-08-01T02:06:50.3280208Z     "msg": "",
2025-08-01T02:06:50.3280471Z     "rc": 0,
2025-08-01T02:06:50.3280878Z     "results_file": "/home/runner/.ansible_async/j917614850547.2282",
2025-08-01T02:06:50.3281405Z     "start": "2025-08-01 02:06:45.054200",
2025-08-01T02:06:50.3282060Z     "started": 1,
2025-08-01T02:06:50.3282352Z     "stderr": "",
2025-08-01T02:06:50.3282652Z     "stderr_lines": [],
2025-08-01T02:06:50.3284038Z     "stdout": "Matching Defaults entries for runner on pkrvmjbmru5nbw0:\n    env_reset, mail_badpass, secure_path=/usr/local/sbin\\:/usr/local/bin\\:/usr/sbin\\:/usr/bin\\:/sbin\\:/bin\\:/snap/bin, use_pty\n\nUser runner may run the following commands on pkrvmjbmru5nbw0:\n    (ALL) NOPASSWD: ALL",
2025-08-01T02:06:50.3285412Z     "stdout_lines": [
2025-08-01T02:06:50.3285864Z         "Matching Defaults entries for runner on pkrvmjbmru5nbw0:",
2025-08-01T02:06:50.3286868Z         "    env_reset, mail_badpass, secure_path=/usr/local/sbin\\:/usr/local/bin\\:/usr/sbin\\:/usr/bin\\:/sbin\\:/bin\\:/snap/bin, use_pty",
2025-08-01T02:06:50.3287743Z         "",
2025-08-01T02:06:50.3288160Z         "User runner may run the following commands on pkrvmjbmru5nbw0:",
2025-08-01T02:06:50.3288709Z         "    (ALL) NOPASSWD: ALL"
2025-08-01T02:06:50.3289072Z     ]
2025-08-01T02:06:50.3289245Z }
2025-08-01T02:06:50.3289336Z 
2025-08-01T02:06:50.3289467Z TASK [debug] *******************************************************************
2025-08-01T02:06:50.3289916Z task path: /home/runner/work/ansible_sudo_check/ansible_sudo_check/sudo_check.yaml:19
2025-08-01T02:06:50.3469486Z ok: [localhost] => {
2025-08-01T02:06:50.3469923Z     "results.stderr_lines": []
2025-08-01T02:06:50.3470279Z }
2025-08-01T02:06:50.3470416Z 
2025-08-01T02:06:50.3470737Z TASK [Save output to /tmp/precheck.txt] ****************************************
2025-08-01T02:06:50.3471537Z task path: /home/runner/work/ansible_sudo_check/ansible_sudo_check/sudo_check.yaml:22
2025-08-01T02:06:50.9029292Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T02:06:50.9029881Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:50.9032153Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424 `" && echo ansible-tmp-1754014010.3671355-2331-44832323484424="` echo /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424 `" ) && sleep 0'
2025-08-01T02:06:50.9034299Z Including module_utils file ansible/__init__.py
2025-08-01T02:06:50.9034902Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T02:06:50.9035551Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T02:06:50.9036172Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T02:06:50.9036871Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T02:06:50.9037640Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T02:06:50.9038322Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T02:06:50.9038785Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T02:06:50.9039249Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T02:06:50.9040047Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T02:06:50.9040653Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T02:06:50.9041106Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T02:06:50.9041532Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T02:06:50.9042293Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T02:06:50.9042767Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T02:06:50.9043246Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T02:06:50.9043698Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T02:06:50.9044138Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T02:06:50.9044565Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T02:06:50.9044984Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T02:06:50.9045416Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T02:06:50.9045832Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T02:06:50.9046234Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T02:06:50.9046651Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T02:06:50.9047119Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T02:06:50.9047548Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T02:06:50.9047955Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T02:06:50.9048557Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T02:06:50.9049537Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpw3houkky TO /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/AnsiballZ_stat.py
2025-08-01T02:06:50.9050888Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/ /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/AnsiballZ_stat.py && sleep 0'
2025-08-01T02:06:50.9052520Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/AnsiballZ_stat.py && sleep 0'
2025-08-01T02:06:50.9053696Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/.1xxrgvz7 TO /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/.source.txt
2025-08-01T02:06:50.9054962Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/ /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/.source.txt && sleep 0'
2025-08-01T02:06:50.9055825Z Including module_utils file ansible/__init__.py
2025-08-01T02:06:50.9056175Z Including module_utils file ansible/module_utils/__init__.py
2025-08-01T02:06:50.9056552Z Including module_utils file ansible/module_utils/basic.py
2025-08-01T02:06:50.9056904Z Including module_utils file ansible/module_utils/_text.py
2025-08-01T02:06:50.9057284Z Including module_utils file ansible/module_utils/common/_utils.py
2025-08-01T02:06:50.9057700Z Including module_utils file ansible/module_utils/common/__init__.py
2025-08-01T02:06:50.9058110Z Including module_utils file ansible/module_utils/common/arg_spec.py
2025-08-01T02:06:50.9058526Z Including module_utils file ansible/module_utils/common/file.py
2025-08-01T02:06:50.9058920Z Including module_utils file ansible/module_utils/common/locale.py
2025-08-01T02:06:50.9059339Z Including module_utils file ansible/module_utils/common/parameters.py
2025-08-01T02:06:50.9059770Z Including module_utils file ansible/module_utils/common/collections.py
2025-08-01T02:06:50.9060194Z Including module_utils file ansible/module_utils/common/process.py
2025-08-01T02:06:50.9060896Z Including module_utils file ansible/module_utils/common/sys_info.py
2025-08-01T02:06:50.9061329Z Including module_utils file ansible/module_utils/common/text/converters.py
2025-08-01T02:06:50.9062706Z Including module_utils file ansible/module_utils/common/text/__init__.py
2025-08-01T02:06:50.9063162Z Including module_utils file ansible/module_utils/common/text/formatters.py
2025-08-01T02:06:50.9063607Z Including module_utils file ansible/module_utils/common/validation.py
2025-08-01T02:06:50.9064031Z Including module_utils file ansible/module_utils/common/warnings.py
2025-08-01T02:06:50.9064436Z Including module_utils file ansible/module_utils/compat/selinux.py
2025-08-01T02:06:50.9064848Z Including module_utils file ansible/module_utils/compat/__init__.py
2025-08-01T02:06:50.9065246Z Including module_utils file ansible/module_utils/distro/__init__.py
2025-08-01T02:06:50.9065649Z Including module_utils file ansible/module_utils/distro/_distro.py
2025-08-01T02:06:50.9066035Z Including module_utils file ansible/module_utils/errors.py
2025-08-01T02:06:50.9066446Z Including module_utils file ansible/module_utils/parsing/convert_bool.py
2025-08-01T02:06:50.9066881Z Including module_utils file ansible/module_utils/parsing/__init__.py
2025-08-01T02:06:50.9067288Z Including module_utils file ansible/module_utils/pycompat24.py
2025-08-01T02:06:50.9067688Z Including module_utils file ansible/module_utils/six/__init__.py
2025-08-01T02:06:50.9068253Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/copy.py
2025-08-01T02:06:50.9069240Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpbowleyka TO /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/AnsiballZ_copy.py
2025-08-01T02:06:50.9070586Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/ /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/AnsiballZ_copy.py && sleep 0'
2025-08-01T02:06:50.9072125Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/AnsiballZ_copy.py && sleep 0'
2025-08-01T02:06:50.9073153Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/ > /dev/null 2>&1 && sleep 0'
2025-08-01T02:06:50.9073690Z changed: [localhost] => {
2025-08-01T02:06:50.9073911Z     "changed": true,
2025-08-01T02:06:50.9074149Z     "checksum": "4f5692ad13d5e860f0a60cf022c1fc041e0ada1e",
2025-08-01T02:06:50.9074473Z     "dest": "/tmp/precheck_pkrvmjbmru5nbw0_sudo.txt",
2025-08-01T02:06:50.9074741Z     "diff": [],
2025-08-01T02:06:50.9074900Z     "gid": 118,
2025-08-01T02:06:50.9075067Z     "group": "docker",
2025-08-01T02:06:50.9075241Z     "invocation": {
2025-08-01T02:06:50.9075424Z         "module_args": {
2025-08-01T02:06:50.9075632Z             "_original_basename": ".1xxrgvz7",
2025-08-01T02:06:50.9075891Z             "attributes": null,
2025-08-01T02:06:50.9076101Z             "backup": false,
2025-08-01T02:06:50.9076362Z             "checksum": "4f5692ad13d5e860f0a60cf022c1fc041e0ada1e",
2025-08-01T02:06:50.9076648Z             "content": null,
2025-08-01T02:06:50.9076882Z             "dest": "/tmp/precheck_pkrvmjbmru5nbw0_sudo.txt",
2025-08-01T02:06:50.9077164Z             "directory_mode": null,
2025-08-01T02:06:50.9077377Z             "follow": false,
2025-08-01T02:06:50.9077574Z             "force": true,
2025-08-01T02:06:50.9077760Z             "group": null,
2025-08-01T02:06:50.9077958Z             "local_follow": null,
2025-08-01T02:06:50.9078160Z             "mode": null,
2025-08-01T02:06:50.9078347Z             "owner": null,
2025-08-01T02:06:50.9078546Z             "remote_src": null,
2025-08-01T02:06:50.9078744Z             "selevel": null,
2025-08-01T02:06:50.9078942Z             "serole": null,
2025-08-01T02:06:50.9079132Z             "setype": null,
2025-08-01T02:06:50.9079479Z             "seuser": null,
2025-08-01T02:06:50.9079979Z             "src": "/home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/.source.txt",
2025-08-01T02:06:50.9080414Z             "unsafe_writes": false,
2025-08-01T02:06:50.9080628Z             "validate": null
2025-08-01T02:06:50.9080820Z         }
2025-08-01T02:06:50.9080970Z     },
2025-08-01T02:06:50.9081156Z     "md5sum": "8d3f62ca09ccba90bcd7e7eae1d20c20",
2025-08-01T02:06:50.9081412Z     "mode": "0644",
2025-08-01T02:06:50.9081581Z     "owner": "runner",
2025-08-01T02:06:50.9082043Z     "size": 272,
2025-08-01T02:06:50.9082420Z     "src": "/home/runner/.ansible/tmp/ansible-tmp-1754014010.3671355-2331-44832323484424/.source.txt",
2025-08-01T02:06:50.9082841Z     "state": "file",
2025-08-01T02:06:50.9083010Z     "uid": 1001
2025-08-01T02:06:50.9083183Z }
2025-08-01T02:06:50.9083266Z 
2025-08-01T02:06:50.9083468Z TASK [Save output to /tmp/precheck.txt with gather artefacts] ******************
2025-08-01T02:06:50.9084001Z task path: /home/runner/work/ansible_sudo_check/ansible_sudo_check/sudo_check.yaml:27
2025-08-01T02:06:51.2642212Z <127.0.0.1> ESTABLISH LOCAL CONNECTION FOR USER: runner
2025-08-01T02:06:51.2642853Z <127.0.0.1> EXEC /bin/sh -c 'echo ~runner && sleep 0'
2025-08-01T02:06:51.2644960Z <127.0.0.1> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/runner/.ansible/tmp `"&& mkdir "` echo /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459 `" && echo ansible-tmp-1754014010.922776-2371-97293189896459="` echo /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459 `" ) && sleep 0'
2025-08-01T02:06:51.2647010Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/stat.py
2025-08-01T02:06:51.2648176Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpi338a3wk TO /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/AnsiballZ_stat.py
2025-08-01T02:06:51.2649792Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/ /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/AnsiballZ_stat.py && sleep 0'
2025-08-01T02:06:51.2651379Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/AnsiballZ_stat.py && sleep 0'
2025-08-01T02:06:51.2653070Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/.ewbnr5nq TO /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/.source.txt
2025-08-01T02:06:51.2654581Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/ /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/.source.txt && sleep 0'
2025-08-01T02:06:51.2655870Z Using module file /opt/hostedtoolcache/Python/3.10.18/x64/lib/python3.10/site-packages/ansible/modules/copy.py
2025-08-01T02:06:51.2656856Z <127.0.0.1> PUT /home/runner/.ansible/tmp/ansible-local-2125nru3yzi5/tmpdpak1_ad TO /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/AnsiballZ_copy.py
2025-08-01T02:06:51.2658161Z <127.0.0.1> EXEC /bin/sh -c 'chmod u+rwx /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/ /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/AnsiballZ_copy.py && sleep 0'
2025-08-01T02:06:51.2659483Z <127.0.0.1> EXEC /bin/sh -c '/opt/hostedtoolcache/Python/3.10.18/x64/bin/python /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/AnsiballZ_copy.py && sleep 0'
2025-08-01T02:06:51.2660510Z <127.0.0.1> EXEC /bin/sh -c 'rm -f -r /home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/ > /dev/null 2>&1 && sleep 0'
2025-08-01T02:06:51.2661066Z changed: [localhost] => {
2025-08-01T02:06:51.2661276Z     "changed": true,
2025-08-01T02:06:51.2661528Z     "checksum": "4f5692ad13d5e860f0a60cf022c1fc041e0ada1e",
2025-08-01T02:06:51.2662887Z     "dest": "/tmp/precheck_pkrvmjbmru5nbw0_sudo1.txt",
2025-08-01T02:06:51.2663175Z     "diff": [],
2025-08-01T02:06:51.2663354Z     "gid": 118,
2025-08-01T02:06:51.2663523Z     "group": "docker",
2025-08-01T02:06:51.2663710Z     "invocation": {
2025-08-01T02:06:51.2663896Z         "module_args": {
2025-08-01T02:06:51.2664110Z             "_original_basename": ".ewbnr5nq",
2025-08-01T02:06:51.2664367Z             "attributes": null,
2025-08-01T02:06:51.2664581Z             "backup": false,
2025-08-01T02:06:51.2664854Z             "checksum": "4f5692ad13d5e860f0a60cf022c1fc041e0ada1e",
2025-08-01T02:06:51.2665153Z             "content": null,
2025-08-01T02:06:51.2665429Z             "dest": "/tmp/precheck_pkrvmjbmru5nbw0_sudo1.txt",
2025-08-01T02:06:51.2665756Z             "directory_mode": null,
2025-08-01T02:06:51.2665978Z             "follow": false,
2025-08-01T02:06:51.2666184Z             "force": true,
2025-08-01T02:06:51.2666376Z             "group": null,
2025-08-01T02:06:51.2666591Z             "local_follow": null,
2025-08-01T02:06:51.2666809Z             "mode": null,
2025-08-01T02:06:51.2666999Z             "owner": null,
2025-08-01T02:06:51.2667187Z             "remote_src": null,
2025-08-01T02:06:51.2667394Z             "selevel": null,
2025-08-01T02:06:51.2667589Z             "serole": null,
2025-08-01T02:06:51.2667786Z             "setype": null,
2025-08-01T02:06:51.2667980Z             "seuser": null,
2025-08-01T02:06:51.2668373Z             "src": "/home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/.source.txt",
2025-08-01T02:06:51.2668816Z             "unsafe_writes": false,
2025-08-01T02:06:51.2669037Z             "validate": null
2025-08-01T02:06:51.2669230Z         }
2025-08-01T02:06:51.2669375Z     },
2025-08-01T02:06:51.2669571Z     "md5sum": "8d3f62ca09ccba90bcd7e7eae1d20c20",
2025-08-01T02:06:51.2669826Z     "mode": "0644",
2025-08-01T02:06:51.2670005Z     "owner": "runner",
2025-08-01T02:06:51.2670186Z     "size": 272,
2025-08-01T02:06:51.2670551Z     "src": "/home/runner/.ansible/tmp/ansible-tmp-1754014010.922776-2371-97293189896459/.source.txt",
2025-08-01T02:06:51.2670969Z     "state": "file",
2025-08-01T02:06:51.2671137Z     "uid": 1001
2025-08-01T02:06:51.2671306Z }
2025-08-01T02:06:51.2671387Z 
2025-08-01T02:06:51.2671512Z PLAY RECAP *********************************************************************
2025-08-01T02:06:51.2672115Z localhost                  : ok=6    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
2025-08-01T02:06:51.2672446Z 
2025-08-01T02:06:51.3305732Z Post job cleanup.
2025-08-01T02:06:51.4456984Z Post job cleanup.
2025-08-01T02:06:51.5453896Z [command]/usr/bin/git version
2025-08-01T02:06:51.5494896Z git version 2.50.1
2025-08-01T02:06:51.5542392Z Temporarily overriding HOME='/home/runner/work/_temp/0cc21911-6236-4f3c-8cdf-d550267bdcc9' before making global git config changes
2025-08-01T02:06:51.5543722Z Adding repository directory to the temporary git global config as a safe directory
2025-08-01T02:06:51.5558581Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/ansible_sudo_check/ansible_sudo_check
2025-08-01T02:06:51.5599402Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2025-08-01T02:06:51.5635428Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2025-08-01T02:06:51.5887128Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2025-08-01T02:06:51.5911368Z http.https://github.com/.extraheader
2025-08-01T02:06:51.5924894Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2025-08-01T02:06:51.5958477Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2025-08-01T02:06:51.6301276Z Cleaning up orphan processes
```
