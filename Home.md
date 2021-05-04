{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 1,
   "id": "brazilian-effort",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Collecting ipython-autotime\n",
      "  Downloading ipython_autotime-0.3.1-py2.py3-none-any.whl (6.8 kB)\n",
      "Requirement already satisfied: ipython in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython-autotime) (7.16.1)\n",
      "Requirement already satisfied: backcall in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (0.2.0)\n",
      "Requirement already satisfied: setuptools>=18.5 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (49.6.0.post20210108)\n",
      "Requirement already satisfied: decorator in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (4.4.2)\n",
      "Requirement already satisfied: traitlets>=4.2 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (4.3.3)\n",
      "Requirement already satisfied: jedi>=0.10 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (0.17.2)\n",
      "Requirement already satisfied: pexpect in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (4.8.0)\n",
      "Requirement already satisfied: pickleshare in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (0.7.5)\n",
      "Requirement already satisfied: pygments in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (2.8.0)\n",
      "Requirement already satisfied: prompt-toolkit!=3.0.0,!=3.0.1,<3.1.0,>=2.0.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython->ipython-autotime) (3.0.16)\n",
      "Requirement already satisfied: parso<0.8.0,>=0.7.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from jedi>=0.10->ipython->ipython-autotime) (0.7.1)\n",
      "Requirement already satisfied: wcwidth in /srv/conda/envs/notebook/lib/python3.6/site-packages (from prompt-toolkit!=3.0.0,!=3.0.1,<3.1.0,>=2.0.0->ipython->ipython-autotime) (0.2.5)\n",
      "Requirement already satisfied: ipython-genutils in /srv/conda/envs/notebook/lib/python3.6/site-packages (from traitlets>=4.2->ipython->ipython-autotime) (0.2.0)\n",
      "Requirement already satisfied: six in /srv/conda/envs/notebook/lib/python3.6/site-packages (from traitlets>=4.2->ipython->ipython-autotime) (1.15.0)\n",
      "Requirement already satisfied: ptyprocess>=0.5 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from pexpect->ipython->ipython-autotime) (0.7.0)\n",
      "Installing collected packages: ipython-autotime\n",
      "Successfully installed ipython-autotime-0.3.1\n",
      "time: 486 µs (started: 2021-05-04 05:45:15 +00:00)\n"
     ]
    }
   ],
   "source": [
    "!pip install ipython-autotime\n",
    "%load_ext autotime"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 2,
   "id": "opponent-spanking",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Collecting bing-image-downloader\n",
      "  Downloading bing_image_downloader-1.0.4-py3-none-any.whl (5.0 kB)\n",
      "Installing collected packages: bing-image-downloader\n",
      "Successfully installed bing-image-downloader-1.0.4\n",
      "time: 2.21 s (started: 2021-05-04 05:45:22 +00:00)\n"
     ]
    }
   ],
   "source": [
    "!pip install bing-image-downloader"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 3,
   "id": "informal-november",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 674 ms (started: 2021-05-04 05:45:29 +00:00)\n"
     ]
    }
   ],
   "source": [
    "!mkdir images"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 4,
   "id": "tutorial-battery",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "\n",
      "\n",
      "[!!]Indexing page: 1\n",
      "\n",
      "[%] Indexed 12 Images on Page 1.\n",
      "\n",
      "===============================================\n",
      "\n",
      "[%] Downloading Image #1 from http://www.hdwallpapers.in/download/sunflowers_landscape-1366x768.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #2 from https://cdn.shopify.com/s/files/1/1457/1636/products/Sunflower_Jer_29-11_Web_900x.png?v=1577326274\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #3 from http://tattoomagz.com/wp-content/uploads/2014/05/Simple-black-sunflower-tattoo.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #4 from http://www.minnesotawildflowers.info/udata/r9ndp23q/yellow/sawtooth-sunflower_0827_111846.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #5 from https://i.pinimg.com/736x/7c/04/1b/7c041b752f98aa897f2f4df392cd69ad.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #6 from https://wallpapershome.com/images/wallpapers/sunflower-3840x2160-5k-4k-wallpaper-yellow-12582.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #7 from http://www.wallpapers13.com/wp-content/uploads/2015/12/Awesome-sunflower-wallpaper-012-1280x960.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #8 from http://www.lickthespoon.co.uk/wp-content/gallery/wedding_cakes/jed-and-anna-closeup-sunflowers-1000.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #9 from https://img.wallpapersafari.com/phone/750/1334/44/4/qJbi5v.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #10 from https://68.media.tumblr.com/7253c508edfe98f875aacb6bb3956caa/tumblr_oea6b3Mfpn1vw5e7go2_500.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #11 from https://i.pinimg.com/736x/39/01/7c/39017c4ea1158ba7a7981cde8c86159e.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #12 from https://i.pinimg.com/736x/9e/2e/ab/9e2eabb5a660fdd7b56dd84639ebe137.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "\n",
      "\n",
      "[!!]Indexing page: 2\n",
      "\n",
      "[%] Indexed 12 Images on Page 2.\n",
      "\n",
      "===============================================\n",
      "\n",
      "[%] Downloading Image #13 from http://www.hdwallpapers.in/download/sunflowers_landscape-1366x768.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #14 from https://cdn.shopify.com/s/files/1/1457/1636/products/Sunflower_Jer_29-11_Web_900x.png?v=1577326274\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #15 from http://tattoomagz.com/wp-content/uploads/2014/05/Simple-black-sunflower-tattoo.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #16 from http://www.minnesotawildflowers.info/udata/r9ndp23q/yellow/sawtooth-sunflower_0827_111846.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #17 from https://i.pinimg.com/736x/7c/04/1b/7c041b752f98aa897f2f4df392cd69ad.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #18 from https://wallpapershome.com/images/wallpapers/sunflower-3840x2160-5k-4k-wallpaper-yellow-12582.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #19 from http://www.wallpapers13.com/wp-content/uploads/2015/12/Awesome-sunflower-wallpaper-012-1280x960.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #20 from http://www.lickthespoon.co.uk/wp-content/gallery/wedding_cakes/jed-and-anna-closeup-sunflowers-1000.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #21 from https://img.wallpapersafari.com/phone/750/1334/44/4/qJbi5v.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #22 from https://68.media.tumblr.com/7253c508edfe98f875aacb6bb3956caa/tumblr_oea6b3Mfpn1vw5e7go2_500.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #23 from https://i.pinimg.com/736x/39/01/7c/39017c4ea1158ba7a7981cde8c86159e.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #24 from https://i.pinimg.com/736x/9e/2e/ab/9e2eabb5a660fdd7b56dd84639ebe137.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "\n",
      "\n",
      "[!!]Indexing page: 3\n",
      "\n",
      "[%] Indexed 8 Images on Page 3.\n",
      "\n",
      "===============================================\n",
      "\n",
      "[%] Downloading Image #25 from http://cooldigitalphotography.com/wp-content/uploads/2013/11/Sunflower9.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #26 from https://graceincrease.com/wp-content/uploads/2016/01/sunflower-necklace-2.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #27 from https://i0.wp.com/www.ecstasycoffee.com/wp-content/uploads/2016/09/Cool-Pitbull-Tattoo-Idea.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #28 from http://www.wallpapers13.com/wp-content/uploads/2016/05/Summer-Landscape-Sunset-sky-with-red-cloud-sunlight-field-sunflower-Ulta-HD-Wallpaper-3840x2160-1920x1440.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #29 from https://allforfashiondesign.com/wp-content/uploads/2013/08/m-22.png\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #30 from https://www.hdwallpapers.in/download/colorful_sunflower_during_raining_hd_flowers-1600x900.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "\n",
      "\n",
      "[%] Done. Downloaded 30 images.\n",
      "\n",
      "===============================================\n",
      "\n",
      "time: 28.8 s (started: 2021-05-04 05:45:37 +00:00)\n"
     ]
    }
   ],
   "source": [
    "from bing_image_downloader import downloader \n",
    "downloader.download(\"sunflower\",limit=30,output_dir ='images',adult_filter_off = True)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 5,
   "id": "bibliographic-poster",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "\n",
      "\n",
      "[!!]Indexing page: 1\n",
      "\n",
      "[%] Indexed 12 Images on Page 1.\n",
      "\n",
      "===============================================\n",
      "\n",
      "[%] Downloading Image #1 from http://www.hdwallpapers.in/download/sunflowers_landscape-1366x768.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #2 from https://cdn.shopify.com/s/files/1/1457/1636/products/Sunflower_Jer_29-11_Web_900x.png?v=1577326274\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #3 from http://tattoomagz.com/wp-content/uploads/2014/05/Simple-black-sunflower-tattoo.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #4 from http://www.minnesotawildflowers.info/udata/r9ndp23q/yellow/sawtooth-sunflower_0827_111846.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #5 from https://i.pinimg.com/736x/7c/04/1b/7c041b752f98aa897f2f4df392cd69ad.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #6 from https://wallpapershome.com/images/wallpapers/sunflower-3840x2160-5k-4k-wallpaper-yellow-12582.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #7 from http://www.wallpapers13.com/wp-content/uploads/2015/12/Awesome-sunflower-wallpaper-012-1280x960.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #8 from http://www.lickthespoon.co.uk/wp-content/gallery/wedding_cakes/jed-and-anna-closeup-sunflowers-1000.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #9 from https://img.wallpapersafari.com/phone/750/1334/44/4/qJbi5v.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #10 from https://68.media.tumblr.com/7253c508edfe98f875aacb6bb3956caa/tumblr_oea6b3Mfpn1vw5e7go2_500.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #11 from https://i.pinimg.com/736x/39/01/7c/39017c4ea1158ba7a7981cde8c86159e.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #12 from https://i.pinimg.com/736x/9e/2e/ab/9e2eabb5a660fdd7b56dd84639ebe137.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "\n",
      "\n",
      "[!!]Indexing page: 2\n",
      "\n",
      "[%] Indexed 12 Images on Page 2.\n",
      "\n",
      "===============================================\n",
      "\n",
      "[%] Downloading Image #13 from http://www.hdwallpapers.in/download/sunflowers_landscape-1366x768.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #14 from https://cdn.shopify.com/s/files/1/1457/1636/products/Sunflower_Jer_29-11_Web_900x.png?v=1577326274\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #15 from https://i.pinimg.com/736x/9e/2e/ab/9e2eabb5a660fdd7b56dd84639ebe137.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #16 from http://tattoomagz.com/wp-content/uploads/2014/05/Simple-black-sunflower-tattoo.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #17 from http://www.minnesotawildflowers.info/udata/r9ndp23q/yellow/sawtooth-sunflower_0827_111846.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #18 from https://i.pinimg.com/736x/7c/04/1b/7c041b752f98aa897f2f4df392cd69ad.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #19 from https://wallpapershome.com/images/wallpapers/sunflower-3840x2160-5k-4k-wallpaper-yellow-12582.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #20 from http://www.wallpapers13.com/wp-content/uploads/2015/12/Awesome-sunflower-wallpaper-012-1280x960.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #21 from https://img.wallpapersafari.com/phone/750/1334/44/4/qJbi5v.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #22 from http://www.lickthespoon.co.uk/wp-content/gallery/wedding_cakes/jed-and-anna-closeup-sunflowers-1000.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #23 from https://i.pinimg.com/736x/39/01/7c/39017c4ea1158ba7a7981cde8c86159e.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #24 from https://68.media.tumblr.com/7253c508edfe98f875aacb6bb3956caa/tumblr_oea6b3Mfpn1vw5e7go2_500.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "\n",
      "\n",
      "[!!]Indexing page: 3\n",
      "\n",
      "[%] Indexed 11 Images on Page 3.\n",
      "\n",
      "===============================================\n",
      "\n",
      "[%] Downloading Image #25 from http://tattoomagz.com/wp-content/uploads/2014/05/Simple-black-sunflower-tattoo.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #26 from http://www.minnesotawildflowers.info/udata/r9ndp23q/yellow/sawtooth-sunflower_0827_111846.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #27 from https://wallpapershome.com/images/wallpapers/sunflower-3840x2160-5k-4k-wallpaper-yellow-12582.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #28 from http://www.wallpapers13.com/wp-content/uploads/2015/12/Awesome-sunflower-wallpaper-012-1280x960.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #29 from http://www.lickthespoon.co.uk/wp-content/gallery/wedding_cakes/jed-and-anna-closeup-sunflowers-1000.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "[%] Downloading Image #30 from https://img.wallpapersafari.com/phone/750/1334/44/4/qJbi5v.jpg\n",
      "[%] File Downloaded !\n",
      "\n",
      "\n",
      "\n",
      "[%] Done. Downloaded 30 images.\n",
      "\n",
      "===============================================\n",
      "\n",
      "time: 23.2 s (started: 2021-05-04 05:46:06 +00:00)\n"
     ]
    }
   ],
   "source": [
    "from bing_image_downloader import downloader \n",
    "downloader.download(\"sunflower\",limit=30,output_dir ='images',adult_filter_off = True)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 6,
   "id": "unexpected-colombia",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 1.55 s (started: 2021-05-04 05:46:30 +00:00)\n"
     ]
    }
   ],
   "source": [
    "import os\n",
    "import matplotlib.pyplot as plt\n",
    "import numpy as np\n",
    "from skimage.io import imread\n",
    "from skimage.transform import resize"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 9,
   "id": "starting-helicopter",
   "metadata": {},
   "outputs": [
    {
     "ename": "SyntaxError",
     "evalue": "(unicode error) 'unicodeescape' codec can't decode bytes in position 2-3: truncated \\UXXXXXXXX escape (<ipython-input-9-3aa41065e498>, line 5)",
     "output_type": "error",
     "traceback": [
      "\u001b[0;36m  File \u001b[0;32m\"<ipython-input-9-3aa41065e498>\"\u001b[0;36m, line \u001b[0;32m5\u001b[0m\n\u001b[0;31m    DATADIR = 'C:\\Users\\ayush\\OneDrive\\Desktop\\New folder\\jupyternotebook\\images'\u001b[0m\n\u001b[0m             ^\u001b[0m\n\u001b[0;31mSyntaxError\u001b[0m\u001b[0;31m:\u001b[0m (unicode error) 'unicodeescape' codec can't decode bytes in position 2-3: truncated \\UXXXXXXXX escape\n"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 2.48 ms (started: 2021-05-04 05:48:05 +00:00)\n"
     ]
    }
   ],
   "source": [
    "target = []\n",
    "images = []\n",
    "flat_data= []\n",
    "\n",
    "DATADIR = 'C:/Users/ayush/OneDrive/Desktop/New folder/jupyternotebook/images'\n",
    "CATEGORIES = ['sunflower','rose']\n",
    "\n",
    "for category in CATEGORIES:\n",
    "    category_num = CATEGORIES.index(category)\n",
    "    path = os.path.join(DATADIR,category)\n",
    "    for img in os.listdir(path):\n",
    "        img_array = imread(os.path.join(path,img))\n",
    "        #print(img_array.shape)\n",
    "        #plt.imshow(img_array)\n",
    "        img_resized = resize(img_array,(150,150 ,3))\n",
    "        flat_data.append(img_resized.flatten())\n",
    "        images.append(img_resized)\n",
    "        target.append(category_num)\n",
    "        \n",
    "        \n",
    "flat_data =np.array(flat_data)     \n",
    "target = np.array(target)\n",
    "images= np.array(images)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 10,
   "id": "legendary-guard",
   "metadata": {},
   "outputs": [
    {
     "ename": "ValueError",
     "evalue": "With n_samples=0, test_size=0.3 and train_size=None, the resulting train set will be empty. Adjust any of the aforementioned parameters.",
     "output_type": "error",
     "traceback": [
      "\u001b[0;31m---------------------------------------------------------------------------\u001b[0m",
      "\u001b[0;31mValueError\u001b[0m                                Traceback (most recent call last)",
      "\u001b[0;32m<ipython-input-10-5f75b7fc41c8>\u001b[0m in \u001b[0;36m<module>\u001b[0;34m\u001b[0m\n\u001b[1;32m      1\u001b[0m \u001b[0;32mfrom\u001b[0m \u001b[0msklearn\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mmodel_selection\u001b[0m \u001b[0;32mimport\u001b[0m \u001b[0mtrain_test_split\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0;32m----> 2\u001b[0;31m \u001b[0mX_train\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0mX_test\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0my_train\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0my_test\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0mtrain_test_split\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mflat_data\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0mtarget\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0mtest_size\u001b[0m\u001b[0;34m=\u001b[0m\u001b[0;36m0.3\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0mrandom_state\u001b[0m\u001b[0;34m=\u001b[0m\u001b[0;36m109\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m",
      "\u001b[0;32m/srv/conda/envs/notebook/lib/python3.6/site-packages/sklearn/model_selection/_split.py\u001b[0m in \u001b[0;36mtrain_test_split\u001b[0;34m(test_size, train_size, random_state, shuffle, stratify, *arrays)\u001b[0m\n\u001b[1;32m   2174\u001b[0m     \u001b[0mn_samples\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0m_num_samples\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0marrays\u001b[0m\u001b[0;34m[\u001b[0m\u001b[0;36m0\u001b[0m\u001b[0;34m]\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m   2175\u001b[0m     n_train, n_test = _validate_shuffle_split(n_samples, test_size, train_size,\n\u001b[0;32m-> 2176\u001b[0;31m                                               default_test_size=0.25)\n\u001b[0m\u001b[1;32m   2177\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m   2178\u001b[0m     \u001b[0;32mif\u001b[0m \u001b[0mshuffle\u001b[0m \u001b[0;32mis\u001b[0m \u001b[0;32mFalse\u001b[0m\u001b[0;34m:\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;32m/srv/conda/envs/notebook/lib/python3.6/site-packages/sklearn/model_selection/_split.py\u001b[0m in \u001b[0;36m_validate_shuffle_split\u001b[0;34m(n_samples, test_size, train_size, default_test_size)\u001b[0m\n\u001b[1;32m   1859\u001b[0m             \u001b[0;34m'resulting train set will be empty. Adjust any of the '\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m   1860\u001b[0m             'aforementioned parameters.'.format(n_samples, test_size,\n\u001b[0;32m-> 1861\u001b[0;31m                                                 train_size)\n\u001b[0m\u001b[1;32m   1862\u001b[0m         )\n\u001b[1;32m   1863\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;31mValueError\u001b[0m: With n_samples=0, test_size=0.3 and train_size=None, the resulting train set will be empty. Adjust any of the aforementioned parameters."
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 266 ms (started: 2021-05-04 05:48:56 +00:00)\n"
     ]
    }
   ],
   "source": [
    "from sklearn.model_selection import train_test_split\n",
    "X_train,X_test,y_train,y_test = train_test_split(flat_data,target,test_size=0.3,random_state=109)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 11,
   "id": "equal-atlas",
   "metadata": {},
   "outputs": [
    {
     "ename": "NameError",
     "evalue": "name 'X_train' is not defined",
     "output_type": "error",
     "traceback": [
      "\u001b[0;31m---------------------------------------------------------------------------\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m                                 Traceback (most recent call last)",
      "\u001b[0;32m<ipython-input-11-6d76da61d1af>\u001b[0m in \u001b[0;36m<module>\u001b[0;34m\u001b[0m\n\u001b[1;32m      5\u001b[0m \u001b[0msvc\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0msvm\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mSVC\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mprobability\u001b[0m\u001b[0;34m=\u001b[0m\u001b[0;32mTrue\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m      6\u001b[0m \u001b[0mclf\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0mGridSearchCV\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0msvc\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0mparam_grid\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0;32m----> 7\u001b[0;31m \u001b[0mclf\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mfit\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mX_train\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0my_train\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m: name 'X_train' is not defined"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 93.8 ms (started: 2021-05-04 05:49:06 +00:00)\n"
     ]
    }
   ],
   "source": [
    "from sklearn.model_selection import GridSearchCV\n",
    "from sklearn import svm\n",
    "param_grid = [{'C':[1,10,100,1000],'kernel':['linear']},\n",
    "              {'C':[1,10,100,1000],'gamma':[0.001,0.0001],'kernel':['rbf']},]\n",
    "svc = svm.SVC(probability=True)\n",
    "clf = GridSearchCV(svc,param_grid)\n",
    "clf.fit(X_train,y_train)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 12,
   "id": "structural-interface",
   "metadata": {},
   "outputs": [
    {
     "ename": "NameError",
     "evalue": "name 'X_test' is not defined",
     "output_type": "error",
     "traceback": [
      "\u001b[0;31m---------------------------------------------------------------------------\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m                                 Traceback (most recent call last)",
      "\u001b[0;32m<ipython-input-12-82d26b3fcfd2>\u001b[0m in \u001b[0;36m<module>\u001b[0;34m\u001b[0m\n\u001b[0;32m----> 1\u001b[0;31m \u001b[0my_pred\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0mclf\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mpredict\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mX_test\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m\u001b[1;32m      2\u001b[0m \u001b[0my_pred\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;31mNameError\u001b[0m: name 'X_test' is not defined"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 7.45 ms (started: 2021-05-04 05:49:13 +00:00)\n"
     ]
    }
   ],
   "source": [
    "y_pred = clf.predict(X_test)\n",
    "y_pred"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 13,
   "id": "robust-power",
   "metadata": {},
   "outputs": [
    {
     "ename": "NameError",
     "evalue": "name 'y_test' is not defined",
     "output_type": "error",
     "traceback": [
      "\u001b[0;31m---------------------------------------------------------------------------\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m                                 Traceback (most recent call last)",
      "\u001b[0;32m<ipython-input-13-27d3425f7a85>\u001b[0m in \u001b[0;36m<module>\u001b[0;34m\u001b[0m\n\u001b[0;32m----> 1\u001b[0;31m \u001b[0my_test\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m: name 'y_test' is not defined"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 7.63 ms (started: 2021-05-04 05:49:20 +00:00)\n"
     ]
    }
   ],
   "source": [
    "y_test"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 14,
   "id": "identified-nicaragua",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 880 µs (started: 2021-05-04 05:49:28 +00:00)\n"
     ]
    }
   ],
   "source": [
    "from sklearn.metrics import accuracy_score,confusion_matrix"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 15,
   "id": "worst-battery",
   "metadata": {},
   "outputs": [
    {
     "ename": "NameError",
     "evalue": "name 'y_pred' is not defined",
     "output_type": "error",
     "traceback": [
      "\u001b[0;31m---------------------------------------------------------------------------\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m                                 Traceback (most recent call last)",
      "\u001b[0;32m<ipython-input-15-ef5037e113b2>\u001b[0m in \u001b[0;36m<module>\u001b[0;34m\u001b[0m\n\u001b[0;32m----> 1\u001b[0;31m \u001b[0maccuracy_score\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0my_pred\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0my_test\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m: name 'y_pred' is not defined"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 8.04 ms (started: 2021-05-04 05:49:39 +00:00)\n"
     ]
    }
   ],
   "source": [
    "accuracy_score(y_pred,y_test)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 16,
   "id": "detected-processor",
   "metadata": {},
   "outputs": [
    {
     "ename": "NameError",
     "evalue": "name 'y_pred' is not defined",
     "output_type": "error",
     "traceback": [
      "\u001b[0;31m---------------------------------------------------------------------------\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m                                 Traceback (most recent call last)",
      "\u001b[0;32m<ipython-input-16-2f1257c22532>\u001b[0m in \u001b[0;36m<module>\u001b[0;34m\u001b[0m\n\u001b[0;32m----> 1\u001b[0;31m \u001b[0mconfusion_matrix\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0my_pred\u001b[0m\u001b[0;34m,\u001b[0m\u001b[0my_test\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m",
      "\u001b[0;31mNameError\u001b[0m: name 'y_pred' is not defined"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 7.49 ms (started: 2021-05-04 05:49:58 +00:00)\n"
     ]
    }
   ],
   "source": [
    "confusion_matrix(y_pred,y_test)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 17,
   "id": "vulnerable-locator",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 1.71 ms (started: 2021-05-04 05:50:08 +00:00)\n"
     ]
    }
   ],
   "source": [
    "import pickle\n",
    "pickle.dump(clf,open('img_model.p','wb'))"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 18,
   "id": "proved-transcription",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 1.21 ms (started: 2021-05-04 05:50:14 +00:00)\n"
     ]
    }
   ],
   "source": [
    "model = pickle.load(open('img_model.p','rb'))"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 19,
   "id": "golden-director",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "enter your urlhttps://images-na.ssl-images-amazon.com/images/I/51ca-OUSBML._SY879_.jpg\n",
      "(879, 495, 3)\n"
     ]
    },
    {
     "ename": "NotFittedError",
     "evalue": "This GridSearchCV instance is not fitted yet. Call 'fit' with appropriate arguments before using this estimator.",
     "output_type": "error",
     "traceback": [
      "\u001b[0;31m---------------------------------------------------------------------------\u001b[0m",
      "\u001b[0;31mNotFittedError\u001b[0m                            Traceback (most recent call last)",
      "\u001b[0;32m<ipython-input-19-a96aabb1cbc1>\u001b[0m in \u001b[0;36m<module>\u001b[0;34m\u001b[0m\n\u001b[1;32m      8\u001b[0m \u001b[0mprint\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mimg\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mshape\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m      9\u001b[0m \u001b[0mplt\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mimshow\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mimg_resized\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0;32m---> 10\u001b[0;31m \u001b[0my_out\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0mmodel\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mpredict\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mflat_data\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m\u001b[1;32m     11\u001b[0m \u001b[0my_out\u001b[0m \u001b[0;34m=\u001b[0m\u001b[0mCATEGORIES\u001b[0m\u001b[0;34m[\u001b[0m\u001b[0my_out\u001b[0m\u001b[0;34m[\u001b[0m\u001b[0;36m0\u001b[0m\u001b[0;34m]\u001b[0m\u001b[0;34m]\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m     12\u001b[0m \u001b[0mprint\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0;34mf' PREDICTED OUTPUT: {y_out}'\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;32m/srv/conda/envs/notebook/lib/python3.6/site-packages/sklearn/utils/metaestimators.py\u001b[0m in \u001b[0;36m<lambda>\u001b[0;34m(*args, **kwargs)\u001b[0m\n\u001b[1;32m    118\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m    119\u001b[0m         \u001b[0;31m# lambda, but not partial, allows help() to work with update_wrapper\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0;32m--> 120\u001b[0;31m         \u001b[0mout\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0;32mlambda\u001b[0m \u001b[0;34m*\u001b[0m\u001b[0margs\u001b[0m\u001b[0;34m,\u001b[0m \u001b[0;34m**\u001b[0m\u001b[0mkwargs\u001b[0m\u001b[0;34m:\u001b[0m \u001b[0mself\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mfn\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mobj\u001b[0m\u001b[0;34m,\u001b[0m \u001b[0;34m*\u001b[0m\u001b[0margs\u001b[0m\u001b[0;34m,\u001b[0m \u001b[0;34m**\u001b[0m\u001b[0mkwargs\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m\u001b[1;32m    121\u001b[0m         \u001b[0;31m# update the docstring of the returned function\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m    122\u001b[0m         \u001b[0mupdate_wrapper\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mout\u001b[0m\u001b[0;34m,\u001b[0m \u001b[0mself\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mfn\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;32m/srv/conda/envs/notebook/lib/python3.6/site-packages/sklearn/model_selection/_search.py\u001b[0m in \u001b[0;36mpredict\u001b[0;34m(self, X)\u001b[0m\n\u001b[1;32m    537\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m    538\u001b[0m         \"\"\"\n\u001b[0;32m--> 539\u001b[0;31m         \u001b[0mself\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0m_check_is_fitted\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0;34m'predict'\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m\u001b[1;32m    540\u001b[0m         \u001b[0;32mreturn\u001b[0m \u001b[0mself\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mbest_estimator_\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0mpredict\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mX\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m    541\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;32m/srv/conda/envs/notebook/lib/python3.6/site-packages/sklearn/model_selection/_search.py\u001b[0m in \u001b[0;36m_check_is_fitted\u001b[0;34m(self, method_name)\u001b[0m\n\u001b[1;32m    521\u001b[0m                                  % (type(self).__name__, method_name))\n\u001b[1;32m    522\u001b[0m         \u001b[0;32melse\u001b[0m\u001b[0;34m:\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0;32m--> 523\u001b[0;31m             \u001b[0mcheck_is_fitted\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mself\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m\u001b[1;32m    524\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m    525\u001b[0m     \u001b[0;34m@\u001b[0m\u001b[0mif_delegate_has_method\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mdelegate\u001b[0m\u001b[0;34m=\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0;34m'best_estimator_'\u001b[0m\u001b[0;34m,\u001b[0m \u001b[0;34m'estimator'\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;32m/srv/conda/envs/notebook/lib/python3.6/site-packages/sklearn/utils/validation.py\u001b[0m in \u001b[0;36minner_f\u001b[0;34m(*args, **kwargs)\u001b[0m\n\u001b[1;32m     61\u001b[0m             \u001b[0mextra_args\u001b[0m \u001b[0;34m=\u001b[0m \u001b[0mlen\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0margs\u001b[0m\u001b[0;34m)\u001b[0m \u001b[0;34m-\u001b[0m \u001b[0mlen\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mall_args\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m     62\u001b[0m             \u001b[0;32mif\u001b[0m \u001b[0mextra_args\u001b[0m \u001b[0;34m<=\u001b[0m \u001b[0;36m0\u001b[0m\u001b[0;34m:\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0;32m---> 63\u001b[0;31m                 \u001b[0;32mreturn\u001b[0m \u001b[0mf\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0;34m*\u001b[0m\u001b[0margs\u001b[0m\u001b[0;34m,\u001b[0m \u001b[0;34m**\u001b[0m\u001b[0mkwargs\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m\u001b[1;32m     64\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m     65\u001b[0m             \u001b[0;31m# extra_args > 0\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;32m/srv/conda/envs/notebook/lib/python3.6/site-packages/sklearn/utils/validation.py\u001b[0m in \u001b[0;36mcheck_is_fitted\u001b[0;34m(estimator, attributes, msg, all_or_any)\u001b[0m\n\u001b[1;32m   1039\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m   1040\u001b[0m     \u001b[0;32mif\u001b[0m \u001b[0;32mnot\u001b[0m \u001b[0mattrs\u001b[0m\u001b[0;34m:\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0;32m-> 1041\u001b[0;31m         \u001b[0;32mraise\u001b[0m \u001b[0mNotFittedError\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mmsg\u001b[0m \u001b[0;34m%\u001b[0m \u001b[0;34m{\u001b[0m\u001b[0;34m'name'\u001b[0m\u001b[0;34m:\u001b[0m \u001b[0mtype\u001b[0m\u001b[0;34m(\u001b[0m\u001b[0mestimator\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m.\u001b[0m\u001b[0m__name__\u001b[0m\u001b[0;34m}\u001b[0m\u001b[0;34m)\u001b[0m\u001b[0;34m\u001b[0m\u001b[0;34m\u001b[0m\u001b[0m\n\u001b[0m\u001b[1;32m   1042\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n\u001b[1;32m   1043\u001b[0m \u001b[0;34m\u001b[0m\u001b[0m\n",
      "\u001b[0;31mNotFittedError\u001b[0m: This GridSearchCV instance is not fitted yet. Call 'fit' with appropriate arguments before using this estimator."
     ]
    },
    {
     "data": {
      "image/png": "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\n",
      "text/plain": [
       "<Figure size 432x288 with 1 Axes>"
      ]
     },
     "metadata": {
      "needs_background": "light"
     },
     "output_type": "display_data"
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "time: 10.9 s (started: 2021-05-04 05:50:20 +00:00)\n"
     ]
    }
   ],
   "source": [
    "#testing image\n",
    "flat_data=[]\n",
    "url = input('enter your url')\n",
    "img = imread(url)\n",
    "img_resized = resize(img,(150,150,3))\n",
    "flat_data.append(img_resized.flatten())\n",
    "flat_data = np.array(flat_data)\n",
    "print(img.shape)\n",
    "plt.imshow(img_resized)\n",
    "y_out = model.predict(flat_data)\n",
    "y_out =CATEGORIES[y_out[0]]\n",
    "print(f' PREDICTED OUTPUT: {y_out}')"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 20,
   "id": "arabic-concert",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Collecting streamlit\n",
      "  Downloading streamlit-0.81.0-py2.py3-none-any.whl (8.2 MB)\n",
      "\u001b[K     |████████████████████████████████| 8.2 MB 4.4 MB/s eta 0:00:01\n",
      "\u001b[?25hCollecting validators\n",
      "  Downloading validators-0.18.2-py3-none-any.whl (19 kB)\n",
      "Requirement already satisfied: packaging in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (20.9)\n",
      "Requirement already satisfied: requests in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (2.25.1)\n",
      "Requirement already satisfied: tornado>=5.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (6.1)\n",
      "Collecting click>=7.0\n",
      "  Downloading click-7.1.2-py2.py3-none-any.whl (82 kB)\n",
      "\u001b[K     |████████████████████████████████| 82 kB 1.4 MB/s  eta 0:00:01\n",
      "\u001b[?25hCollecting watchdog\n",
      "  Downloading watchdog-2.0.3-py3-none-manylinux2014_x86_64.whl (74 kB)\n",
      "\u001b[K     |████████████████████████████████| 74 kB 3.9 MB/s  eta 0:00:01\n",
      "\u001b[?25hRequirement already satisfied: pandas>=0.21.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (1.1.5)\n",
      "Collecting gitpython\n",
      "  Downloading GitPython-3.1.14-py3-none-any.whl (159 kB)\n",
      "\u001b[K     |████████████████████████████████| 159 kB 54.0 MB/s eta 0:00:01\n",
      "\u001b[?25hCollecting altair>=3.2.0\n",
      "  Downloading altair-4.1.0-py3-none-any.whl (727 kB)\n",
      "\u001b[K     |████████████████████████████████| 727 kB 54.3 MB/s eta 0:00:01\n",
      "\u001b[?25hCollecting protobuf!=3.11,>=3.6.0\n",
      "  Downloading protobuf-3.15.8-cp36-cp36m-manylinux1_x86_64.whl (1.0 MB)\n",
      "\u001b[K     |████████████████████████████████| 1.0 MB 53.7 MB/s eta 0:00:01\n",
      "\u001b[?25hCollecting toml\n",
      "  Downloading toml-0.10.2-py2.py3-none-any.whl (16 kB)\n",
      "Requirement already satisfied: blinker in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (1.4)\n",
      "Collecting base58\n",
      "  Downloading base58-2.1.0-py3-none-any.whl (5.6 kB)\n",
      "Requirement already satisfied: pillow>=6.2.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (8.2.0)\n",
      "Collecting pyarrow\n",
      "  Downloading pyarrow-4.0.0-cp36-cp36m-manylinux2014_x86_64.whl (21.9 MB)\n",
      "\u001b[K     |████████████████████████████████| 21.9 MB 73.0 MB/s eta 0:00:01\n",
      "\u001b[?25hRequirement already satisfied: python-dateutil in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (2.8.1)\n",
      "Collecting pydeck>=0.1.dev5\n",
      "  Downloading pydeck-0.6.2-py2.py3-none-any.whl (4.2 MB)\n",
      "\u001b[K     |████████████████████████████████| 4.2 MB 62.5 MB/s eta 0:00:01\n",
      "\u001b[?25hCollecting astor\n",
      "  Downloading astor-0.8.1-py2.py3-none-any.whl (27 kB)\n",
      "Collecting cachetools>=4.0\n",
      "  Downloading cachetools-4.2.2-py3-none-any.whl (11 kB)\n",
      "Collecting tzlocal\n",
      "  Downloading tzlocal-2.1-py2.py3-none-any.whl (16 kB)\n",
      "Requirement already satisfied: numpy in /srv/conda/envs/notebook/lib/python3.6/site-packages (from streamlit) (1.19.5)\n",
      "Requirement already satisfied: toolz in /srv/conda/envs/notebook/lib/python3.6/site-packages (from altair>=3.2.0->streamlit) (0.11.1)\n",
      "Requirement already satisfied: jinja2 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from altair>=3.2.0->streamlit) (2.11.3)\n",
      "Requirement already satisfied: jsonschema in /srv/conda/envs/notebook/lib/python3.6/site-packages (from altair>=3.2.0->streamlit) (3.2.0)\n",
      "Requirement already satisfied: entrypoints in /srv/conda/envs/notebook/lib/python3.6/site-packages (from altair>=3.2.0->streamlit) (0.3)\n",
      "Requirement already satisfied: pytz>=2017.2 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from pandas>=0.21.0->streamlit) (2021.1)\n",
      "Requirement already satisfied: six>=1.9 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from protobuf!=3.11,>=3.6.0->streamlit) (1.15.0)\n",
      "Requirement already satisfied: ipywidgets>=7.0.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from pydeck>=0.1.dev5->streamlit) (7.6.3)\n",
      "Requirement already satisfied: traitlets>=4.3.2 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from pydeck>=0.1.dev5->streamlit) (4.3.3)\n",
      "Requirement already satisfied: ipykernel>=5.1.2 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from pydeck>=0.1.dev5->streamlit) (5.5.0)\n",
      "Requirement already satisfied: ipython>=5.0.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (7.16.1)\n",
      "Requirement already satisfied: jupyter-client in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (6.1.11)\n",
      "Requirement already satisfied: jedi>=0.10 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (0.17.2)\n",
      "Requirement already satisfied: pexpect in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (4.8.0)\n",
      "Requirement already satisfied: setuptools>=18.5 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (49.6.0.post20210108)\n",
      "Requirement already satisfied: decorator in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (4.4.2)\n",
      "Requirement already satisfied: prompt-toolkit!=3.0.0,!=3.0.1,<3.1.0,>=2.0.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (3.0.16)\n",
      "Requirement already satisfied: pygments in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (2.8.0)\n",
      "Requirement already satisfied: pickleshare in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (0.7.5)\n",
      "Requirement already satisfied: backcall in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (0.2.0)\n",
      "Requirement already satisfied: nbformat>=4.2.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (5.1.2)\n",
      "Requirement already satisfied: jupyterlab-widgets>=1.0.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (1.0.0)\n",
      "Requirement already satisfied: widgetsnbextension~=3.5.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (3.5.1)\n",
      "Requirement already satisfied: parso<0.8.0,>=0.7.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from jedi>=0.10->ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (0.7.1)\n",
      "Requirement already satisfied: MarkupSafe>=0.23 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from jinja2->altair>=3.2.0->streamlit) (1.1.1)\n",
      "Requirement already satisfied: jupyter-core in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbformat>=4.2.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (4.7.1)\n",
      "Requirement already satisfied: ipython-genutils in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbformat>=4.2.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.2.0)\n",
      "Requirement already satisfied: pyrsistent>=0.14.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from jsonschema->altair>=3.2.0->streamlit) (0.17.3)\n",
      "Requirement already satisfied: attrs>=17.4.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from jsonschema->altair>=3.2.0->streamlit) (20.3.0)\n",
      "Requirement already satisfied: importlib-metadata in /srv/conda/envs/notebook/lib/python3.6/site-packages (from jsonschema->altair>=3.2.0->streamlit) (3.4.0)\n",
      "Requirement already satisfied: wcwidth in /srv/conda/envs/notebook/lib/python3.6/site-packages (from prompt-toolkit!=3.0.0,!=3.0.1,<3.1.0,>=2.0.0->ipython>=5.0.0->ipykernel>=5.1.2->pydeck>=0.1.dev5->streamlit) (0.2.5)\n",
      "Requirement already satisfied: notebook>=4.4.1 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (6.2.0)\n",
      "Requirement already satisfied: prometheus-client in /srv/conda/envs/notebook/lib/python3.6/site-packages (from notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.9.0)\n",
      "Requirement already satisfied: pyzmq>=17 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (22.0.3)\n",
      "Requirement already satisfied: terminado>=0.8.3 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.9.2)\n",
      "Requirement already satisfied: Send2Trash>=1.5.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (1.5.0)\n",
      "Requirement already satisfied: argon2-cffi in /srv/conda/envs/notebook/lib/python3.6/site-packages (from notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (20.1.0)\n",
      "Requirement already satisfied: nbconvert in /srv/conda/envs/notebook/lib/python3.6/site-packages (from notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (6.0.7)\n",
      "Requirement already satisfied: ptyprocess in /srv/conda/envs/notebook/lib/python3.6/site-packages (from terminado>=0.8.3->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.7.0)\n",
      "Requirement already satisfied: cffi>=1.0.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from argon2-cffi->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (1.14.5)\n",
      "Requirement already satisfied: pycparser in /srv/conda/envs/notebook/lib/python3.6/site-packages (from cffi>=1.0.0->argon2-cffi->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (2.20)\n",
      "Collecting gitdb<5,>=4.0.1\n",
      "  Downloading gitdb-4.0.7-py3-none-any.whl (63 kB)\n",
      "\u001b[K     |████████████████████████████████| 63 kB 2.7 MB/s  eta 0:00:01\n",
      "\u001b[?25hCollecting smmap<5,>=3.0.1\n",
      "  Downloading smmap-4.0.0-py2.py3-none-any.whl (24 kB)\n",
      "Requirement already satisfied: typing-extensions>=3.6.4 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from importlib-metadata->jsonschema->altair>=3.2.0->streamlit) (3.7.4.3)\n",
      "Requirement already satisfied: zipp>=0.5 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from importlib-metadata->jsonschema->altair>=3.2.0->streamlit) (3.4.0)\n",
      "Requirement already satisfied: pandocfilters>=1.4.1 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (1.4.2)\n",
      "Requirement already satisfied: mistune<2,>=0.8.1 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.8.4)\n",
      "Requirement already satisfied: defusedxml in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.6.0)\n",
      "Requirement already satisfied: nbclient<0.6.0,>=0.5.0 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.5.2)\n",
      "Requirement already satisfied: bleach in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (3.3.0)\n",
      "Requirement already satisfied: jupyterlab-pygments in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.1.2)\n",
      "Requirement already satisfied: testpath in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.4.4)\n",
      "Requirement already satisfied: async-generator in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbclient<0.6.0,>=0.5.0->nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (1.10)\n",
      "Requirement already satisfied: nest-asyncio in /srv/conda/envs/notebook/lib/python3.6/site-packages (from nbclient<0.6.0,>=0.5.0->nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (1.4.3)\n",
      "Requirement already satisfied: webencodings in /srv/conda/envs/notebook/lib/python3.6/site-packages (from bleach->nbconvert->notebook>=4.4.1->widgetsnbextension~=3.5.0->ipywidgets>=7.0.0->pydeck>=0.1.dev5->streamlit) (0.5.1)\n",
      "Requirement already satisfied: pyparsing>=2.0.2 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from packaging->streamlit) (2.4.7)\n",
      "Requirement already satisfied: urllib3<1.27,>=1.21.1 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from requests->streamlit) (1.26.3)\n",
      "Requirement already satisfied: chardet<5,>=3.0.2 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from requests->streamlit) (4.0.0)\n",
      "Requirement already satisfied: idna<3,>=2.5 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from requests->streamlit) (2.10)\n",
      "Requirement already satisfied: certifi>=2017.4.17 in /srv/conda/envs/notebook/lib/python3.6/site-packages (from requests->streamlit) (2020.12.5)\n",
      "Installing collected packages: smmap, gitdb, watchdog, validators, tzlocal, toml, pydeck, pyarrow, protobuf, gitpython, click, cachetools, base58, astor, altair, streamlit\n",
      "Successfully installed altair-4.1.0 astor-0.8.1 base58-2.1.0 cachetools-4.2.2 click-7.1.2 gitdb-4.0.7 gitpython-3.1.14 protobuf-3.15.8 pyarrow-4.0.0 pydeck-0.6.2 smmap-4.0.0 streamlit-0.81.0 toml-0.10.2 tzlocal-2.1 validators-0.18.2 watchdog-2.0.3\n",
      "Collecting pyngrok==4.1.1\n",
      "  Downloading pyngrok-4.1.1.tar.gz (18 kB)\n",
      "Collecting future\n",
      "  Downloading future-0.18.2.tar.gz (829 kB)\n",
      "\u001b[K     |████████████████████████████████| 829 kB 5.4 MB/s eta 0:00:01\n",
      "\u001b[?25hRequirement already satisfied: PyYAML in /srv/conda/envs/notebook/lib/python3.6/site-packages (from pyngrok==4.1.1) (5.4.1)\n",
      "Building wheels for collected packages: pyngrok, future\n",
      "  Building wheel for pyngrok (setup.py) ... \u001b[?25ldone\n",
      "\u001b[?25h  Created wheel for pyngrok: filename=pyngrok-4.1.1-py3-none-any.whl size=15969 sha256=7baf5fad529afaf94d5450694bb22d81e7ae8fd5add5edd65efcc21203d2de29\n",
      "  Stored in directory: /home/jovyan/.cache/pip/wheels/d4/f6/e4/0bc08360317a79195d25e68c7a6c9ab5a854a336a6fdc2e05e\n",
      "  Building wheel for future (setup.py) ... \u001b[?25ldone\n",
      "\u001b[?25h  Created wheel for future: filename=future-0.18.2-py3-none-any.whl size=491059 sha256=efe7eb79e613c119f038da0532e12e7b93110162e5db00f23463db6b5aaac2d2\n",
      "  Stored in directory: /home/jovyan/.cache/pip/wheels/6e/9c/ed/4499c9865ac1002697793e0ae05ba6be33553d098f3347fb94\n",
      "Successfully built pyngrok future\n",
      "Installing collected packages: future, pyngrok\n",
      "Successfully installed future-0.18.2 pyngrok-4.1.1\n",
      "time: 15.6 s (started: 2021-05-04 05:50:43 +00:00)\n"
     ]
    }
   ],
   "source": [
    "!pip install streamlit\n",
    "!pip install pyngrok==4.1.1\n",
    "from pyngrok import ngrok"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 21,
   "id": "italian-external",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Writing app.py\n",
      "time: 3.06 ms (started: 2021-05-04 05:51:02 +00:00)\n"
     ]
    }
   ],
   "source": [
    "%%writefile app.py\n",
    "import streamlit as st\n",
    "import numpy as np\n",
    "import pickle\n",
    "from skimage.io import imread\n",
    "from skimage.transform import resize\n",
    "from PIL import Image\n",
    "st.title('Image Classifier')\n",
    "st.text('Upload Image')\n",
    "\n",
    "model = pickle.load(open('img_model.p','rb'))\n",
    "\n",
    "uploaded_file = st.file_uploader(\"Choose an image....\", type =\"jpg\")\n",
    "if uploaded_file is not None:\n",
    "    img = Image.open(uploaded_file)\n",
    "    st.image (img,caption = 'Uploaded Image')\n",
    "    \n",
    "    if st.button('PREDICT'):\n",
    "        CATEGORIES = ['sunflower','rose']\n",
    "        st.write('Resultt...')\n",
    "        flat_data =[]\n",
    "        img = np.array(img)\n",
    "        img_resized = resize(img,(150,150,3))\n",
    "        flat_data.append(img_resized.flatten())\n",
    "        flat_data = np.array(flat_data)\n",
    "        y_out = model.predict(flat_data)\n",
    "        y_out =CATEGORIES[y_out[0]]\n",
    "        st.title(f' PREDICTED OUTPUT: {y_out}')\n",
    "        q = model.predict_proba(flat_data)\n",
    "        for index, item in enumerate(CATEGORIES):\n",
    "            st.write(f'{item}: {q[0][index]*100}')"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "little-portable",
   "metadata": {},
   "outputs": [],
   "source": [
    "!streamlit run app.py"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.6.13"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}