改
yum install db4 db4-devel db4-utils
vim /etc/pam.d/vsftpd### ## * 
***

#%PAM-1.0
session    optional     pam_keyinit.so    force revoke
添加
#vsftpuser
auth sufficient /lib64/security/pam_userdb.so db=/etc/vsftpd/virtusers
account sufficient /lib64/security/pam_userdb.so db=/etc/vsftpd/virtusers
###
auth       required     pam_listfile.so item=user sense=deny file=/etc/vsftpd/ftpusers onerr=succeed
auth       required     pam_shells.so
auth       include      password-auth
account    include      password-auth
session    required     pam_loginuid.so
session    include      password-auth

注意：拷贝vsftpd.conf 要给这个文件附加644权限
chmod 644 vsftpd.conf
mkdir vconf  (根据vsftp配置建立)
cd vconf/
vim upp_test
local_root=/opt/idc/bills/upp_test
write_enable=YES
anon_umask=022
anon_world_readable_only=NO
anon_upload_enable=YES
anon_mkdir_write_enable=YES
anon_other_write_enable=YES
----------------------------------------------
chown -R ftp.ftp /opt/idc/bills/upp_test
vim /etc/vsftpd/virtusers   （建立用户认证的文件 和这个对应/etc/pam.d/vsftpd）
db_load -T -t hash -f  virtusers virtusers.db （认证信息写入数据库）
/etc/init.d/vsftpd restart
systemctl restart vsftpd.service
