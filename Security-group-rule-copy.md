# Shell script

`
#!/usr/bin/bash

VPCSHELLPATH="/home/ec2-user/script"
LOCALTIME=`date +%Y%m%d_%H%M`
cd ${VPCSHELLPATH}
source ${VPCSHELLPATH}/functions_jq.sh
source ${VPCSHELLPATH}/sgshell.sh
touch ${VPCSHELLPATH}/RULE.log.${LOCALTIME}
#LOGFILES="${VPCSHELLPATH}/sglog.log"
LOGFILES=${VPCSHELLPATH}/RULE.log.${LOCALTIME}
export LOGFILES
fecho "# start."
fecho "##-- Security Groups create"
for LINE in $(cat ./sglist.mmd)
do

        # Split line
        ASIS_ID=$(echo $LINE | cut -d "," -f1)
        TOBE_ID=$(echo $LINE | cut -d "," -f2)
        CLIOPTS=$(echo $LINE | cut -d "," -f3)
        PROFILE="--profile $CLIOPTS"

        secho "IDS=\"${ASIS_ID},${TOBE_ID}"\"

        RULES=$(aws ec2 describe-security-groups --group-id ${ASIS_ID} ${PROFILE} --output json )
        IN_RULE=$(echo $RULES | jq -r '.SecurityGroups[0].IpPermissions')
        OUT_RULE=$(echo $RULES | jq -r '.SecurityGroups[0].IpPermissionsEgress')
        #echo $OUT_RULE

        aws ec2 authorize-security-group-ingress --group-id $TOBE_ID --ip-permissions "$IN_RULE" ${PROFILE}
        aws ec2 authorize-security-group-egress --group-id $TOBE_ID --ip-permissions "$OUT_RULE" ${PROFILE}


done
`

#  function shell
`
#!/usr/bin/bash

# echo & log file add command
function fecho()
{
    echo "${1}"
    if [ "" != "${LOGFILES}" ]
        then
            echo "${1}" >> ${LOGFILES}
        fi
}
# echo & log & shell file add command
function secho()
{
    fecho "${1}"
        if [ "" != "${SHELLFILE}" ]
        then
            echo "${1}" >> ${SHELLFILE}
        fi
}
# pipeline data
function zecho()
{
  while read data
  do
      fecho "${data}"
  done
}
`