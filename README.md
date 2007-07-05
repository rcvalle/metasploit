# Metasploit

- [exploit/osx/samba/lsa_transnames_heap](https://www.rapid7.com/db/modules/exploit/osx/samba/lsa_transnames_heap)  
  This module triggers a heap overflow in the LSA RPC service of the Samba daemon. This module uses the szone_free() to overwrite the size() or free() pointer in initial_malloc_zones structure.

[^1]: Descriptions from [Metasploit Framework](https://github.com/rapid7/metasploit-framework).
