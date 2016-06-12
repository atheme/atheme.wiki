## Atheme Modules

**Core Modules**    
_Protocol Modules_ (Select based on the ircd your network is using)  
``modules/protocol/asuka`` Asuka 1.2.1 or later  
``modules/protocol/bahamut`` Bahamut 1.8.x  
``modules/protocol/charybdis`` Charybdis IRCd  
``modules/protocol/dreamforge`` DreamForge 4.6.7 or later  
``modules/protocol/inspircd`` InspIRCd 2.0  
``modules/protocol/ratbox`` ircd-ratbox 2.0 and later  
``modules/protocol/ircnet`` IRCNet ircd (ircd 2.11)  
``modules/protocol/ircd-seven`` ircd-seven  
``modules/protocol/nefarious`` Nefarious IRCu 0.4.0 or later  
``modules/protocol/ngircd`` ngIRCd 19 or later _experimental_  
``modules/protocol/unreal`` Unreal 3.2.x  
``modules/protocol/unreal4`` Unreal 4.x    

_Protocol Mixins_ (These should be used when you do not have/want to have certain features on your network)  
``modules/protocol/mixin_nohalfops`` Disable halfops  
``modules/protocol/mixin_noholdnick`` Disable holdnick (use enforcer clients)  
``modules/protocol/mixin_noprotect`` Disable "protect" mode on channels  
``modules/protocol/mixin_noowner`` Disable "owner" mode on channels    

_Database backend file_ (What type of database should Atheme use - only 1 can be used)  
``modules/backend/flatfile`` Atheme 0.1 flatfile database format  
``modules/backend/opensex`` Open Services Exchange database format **recommended**    

_Crypto Module_ (Encrypts passwords in your services database)  
``modules/crypto/pbkdf2v2`` PBKDF2 cryptography **(new)**  
``modules/crypto/pbkdf2`` PBKDF2 cryptography _(old)_  
``modules/crypto/posix`` POSIX-style crypt(3)  
``modules/crypto/ircservices`` IRCServices (also Anope etc) compatibility  
``modules/crypto/rawmd5`` Raw MD5 (Anope compatibility)  
``modules/crypto/rawsha1`` Raw SHA1 (Anope compatibility)  
_(The ircservices, rawmd5 and rawsha1 modules are only recommended for use with a database converted from other services with password encryption.)_    
_To transition between crypto schemes, load the preferred scheme first and as users login, they will be migrated to the new preferred scheme._  
**Example**  
``loadmodule "modules/crypto/pbkdf2v2";``  
``loadmodule "modules/crypto/pbkdf2";``  
``loadmodule "modules/crypto/posix";``  
``loadmodule "modules/crypto/ircservices";``    
**The rawsha1 and pbkdf2/pbkdf2v2 crypto methods require OpenSSL.**    

_External Authentication Module_  
``modules/auth/ldap`` LDAP    

_NickServ Modules_  
``modules/nickserv/main`` Core NickServ components  
``modules/nickserv/access`` Nickname access lists (hostmasks) [[NickServ:ACCESS]]  
``modules/nickserv/badmail`` Bad email address blocking  
``modules/nickserv/cert`` CertFP fingerprint management  [[NickServ:CERT]]  
``modules/nickserv/cracklib`` CrackLib password validation _(Requires CrackLid be installed on your system)_  
``modules/nickserv/drop`` [[NickServ:DROP]] command  
``modules/nickserv/enforce`` Nickname enforcement  
``modules/nickserv/ghost`` [[NickServ:GHOST]] command  
``modules/nickserv/group`` GROUP and UNGROUP commands  
``modules/nickserv/help`` HELP command  
``modules/nickserv/hold`` Nickname expiry override [[NickServ:HOLD]]  
``modules/nickserv/identify`` [[NickServ:IDENTIFY]] command  
``modules/nickserv/info`` [[NickServ:INFO]] command  
``modules/nickserv/info_lastquit`` Last quit message in INFO  
``modules/nickserv/list`` [[NickServ:LIST]] command  
``modules/nickserv/listmail`` [[NickServ:LISTMAIL]] command  
``modules/nickserv/listownmail`` [[NickServ:LISTOWNMAIL]] command  
``modules/nickserv/login`` [[NickServ:LOGIN]] command _(for no_nick_ownership)_  
``modules/nickserv/logout`` [[NickServ:LOGOUT]] command  
``modules/nickserv/mark`` [[NickServ:MARK]] command  
``modules/nickserv/freeze`` [[NickServ:FREEZE]] command  
``modules/nickserv/listchans`` [[NickServ:LISTCHANS]] command  
``modules/nickserv/listgroups`` [[NickServ:LISTGROUPS]] command  
``modules/nickserv/register`` [[NickServ:REGISTER]] command  
``modules/nickserv/regnolimit`` Bypass registration limits [[NickServ:REGNOLIMIT]]  
``modules/nickserv/resetpass`` Password reset [[NickServ:RESETPASS]]  
``modules/nickserv/restrict`` [[NickServ:RESTRICT]] command  
``modules/nickserv/return`` Password return [[NickServ:RETURN]]  
``modules/nickserv/sendpass`` Password retrieval [[NickServ:SENDPASS]]  
``modules/nickserv/sendpass_user`` Password retrieval allowed to normal users  
``modules/nickserv/set_core`` SET command core  
``modules/nickserv/set_accountname`` Change primary nickname [[NickServ:SET:ACCOUNTNAME]]  
``modules/nickserv/set_email`` [[NickServ:SET:EMAIL]] command  
``modules/nickserv/set_emailmemos`` [[NickServ:SET:EMAILMEMOS]] command  
``modules/nickserv/set_enforcetime`` [[NickServ:SET:ENFORCETIME]] command  
``modules/nickserv/set_hidemail`` [[NickServ:SET:HIDEMAIL]] command  
``modules/nickserv/set_language`` [[NickServ:SET:LANGUAGE]] command  
``modules/nickserv/set_nevergroup`` [[NickServ:SET:NEVERGROUP]] command  
``modules/nickserv/set_neverop`` [[NickServ:SET:NEVEROP]] command  
``modules/nickserv/set_nogreet`` [[NickServ:SET:NOGREET]] command  
``modules/nickserv/set_nomemo`` [[NickServ:SET:NOMEMO]] command  
``modules/nickserv/set_noop`` [[NickServ:SET:NOOP]] command  
``modules/nickserv/set_password`` [[NickServ:SET:PASSWORD]] command  
``modules/nickserv/set_privmsg`` PRIVMSG instead of NOTICE [[NickServ:SET:PRIVMSG]]  
``modules/nickserv/set_private`` Account info hiding [[NickServ:SET:PRIVATE]]  
``modules/nickserv/set_property`` [[NickServ:SET:PROPERTY]] command  
``modules/nickserv/set_pubkey`` [[NickServ:SET:PUBKEY]] command  
``modules/nickserv/set_quietchg`` [[NickServ:SET:QUIETCHG]] command  
``modules/nickserv/setpass`` Password retrieval uses code (SETPASS cmd)  
``modules/nickserv/status`` [[NickServ:STATUS]] command  
``modules/nickserv/taxonomy`` Nickname metadata viewer [[NickServ:TAXONOMY]]  
``modules/nickserv/vacation`` [[NickServ:VACATION]] command  
``modules/nickserv/verify`` [[NickServ:VERIFY]] command  
``modules/nickserv/vhost`` [[NickServ:VHOST]] command    
** Under construction - more content coming soon! **