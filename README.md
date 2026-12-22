# NKP Manual-Install

The intent of this page is to provide a simple guide for a minimal setup of NKP on Prism Central.

Disclaimer:
This procedure is not supported by Nutanix or me. It is not meant for production deployments.

1. Create new Ubuntu OS image in Prism Central: A version of Ubunto can be [copied from here](https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img).
2. Add nkp-base image to Prism Central
    - Got to: https://portal.nutanix.com/page/downloads?product=nkp
    - Select "NKP Operating Sytems Images" in the top drop down
    - Filter by the desired NKP version (i.e - 2.19.1)
    - Look for "NKP Node OS Image (Ubuntu Linux 24.04 - CIS Hardened) for AHV
    - Click the dots on the right and select Copy download link
    - Go to Prism Central and create the image from the copied ULR (it is time limited so you may have to get a new link if it expires)
3. Create Jumpbox VM, use the Ubuntu image created in step 1
4. Follow the provided Jumpbox setup instructions: https://gist.github.com/ryandotclair/644796f3fbfda8f602c4ab89b7bae39a  
    - Bundle url: https://portal.nutanix.com/page/downloads?product=nkp
5. Clone this repo in the jump-box: https://github.com/aarontorg/nkp-manual-install.git
6. Go to the nkp-manual-install directory where you cloned this repo.    
7. Modify variables in env.vars file to fit your install
8. Verify proxy and cert issues
    - If proxy you will have to add the following arguments to the command in the script with their values hard coded or also adding corresponding vars in the env.vars file
        --http-proxy string                               
        --https-proxy string
        --no-proxy comma-separated-string
    - If cert issues prevent from downloading items from github and other places switch to airgapped mode
        --airgapped=true
9. Run nkp-mgmt-install.sh script. This will take approximately 30-40 mins


- To get the username/password and the url, execute the `nkp get dashboard ` command if it did not happen automatically.