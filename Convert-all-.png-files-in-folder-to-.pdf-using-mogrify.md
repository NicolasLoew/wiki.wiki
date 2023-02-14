This converts and replaces all .png files in a folder to .pdf files. Also works with .jpg

`mogrify -format pdf /home/ubuntu/*.png`

**Common Errors:**

* Command won't run due to security policy error:
1. Check to see if you have ghostscript: `gs --version`
2. `cd /etc/ImageMagick-6`
3. `sudo nano policy.xml`
4. You should comment out the following: <br>
`<!--`
`<policy domain="coder" rights="none" pattern="PS" />` <br>
`<policy domain="coder" rights="none" pattern="PS2" />`<br>
`<policy domain="coder" rights="none" pattern="PS3" />`<br>
`<policy domain="coder" rights="none" pattern="EPS" />`<br>
`<policy domain="coder" rights="none" pattern="PDF" />`<br>
`<policy domain="coder" rights="none" pattern="XPS" />`<br>
`-->`

5. Save and exit and try again.


**More info:**
https://linuxhint.com/imagemagick-convert-pdf-png/
https://imagemagick.org/script/mogrify.php
https://imagemagick.org/discourse-server/viewtopic.php?t=34728

