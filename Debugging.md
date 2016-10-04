### TDA
To cleanup the dumps:

Linux: `sed -i bak 's/prio=[0-9]{1,2} os_prio=[0-9]{1,2}/prio=5/g' <filename>`

MacOS: `sed -i '' -E 's/prio=[0-9]{1,2} os_prio=-?[0-9]{1,2}/prio=5/g' <filename>` 