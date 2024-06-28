https://github.com/D-codE-Hub/Frappe-ERPNext-Version-15--in-Ubuntu-22.04-LTS/blob/main/README.md


video 1-   https://www.youtube.com/watch?v=TReR0I0O1Xo
video 2-   https://discuss.frappe.io/t/nginx-default-page-displayed-instead-of-erpnext/5895/14


```
sudo apt update
sudo apt install python3-minimal build-essential python3-setuptools python3-dev libffi-dev libssl-dev mariadb-server redis-server nginx
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt install -y nodejs
sudo apt install nodejs npm
sudo npm install -g yarn
sudo apt install -y xvfb libfontconfig wkhtmltopdf

##install python3-venv python3-dev if any error occured
sudo apt install python3-venv python3-dev
python3 -m venv myenv
source myenv/bin/activate

## install bench
pip install frappe-bench

## now bench is installed

bench init frappe-bench --frappe-branch version-13 --python python3

or

bench init frappe-bench --frappe-branch version-13 --python python3.9

cd frappe-bench
bench new-site frappe.shoppre.com

## install erpnext
bench get-app erpnext --branch version-13
bench --site frappe.shoppre.com install-app erpnext
##install hrms for hr module
bench get-app hrms --branch version-13
bench --site frappe.shoppre.com install-app hrms
bench start

```