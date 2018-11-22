How to add multi-port & lobby support `to a client to allow multiple worlds to be hosted per IP address.

`Settings.java` add
```
public static final boolean SERVER_PORTS = true;
public static boolean LOBBY = true;
```

`Class188_Sub1_Sub2.java`

Refactored
```
static final boolean switchWorld(int id, byte b, String address) {
		anInt9341++;
		if (b != 27) {
			anIntArray9345 = null;
		}
		if (Class240.signlink.isSigned) {
			Class181.server = new Server();
			Class181.server.id = id;
			Class181.server.ipAddress = address;
			if(Settings.SERVER_PORTS) {
				Class181.server.firstPort = Class181.server.secondPort = Class181.server.id + 1;
			}
			if (Node_Sub38_Sub1.mode != Class240.LIVE) {
				Class181.server.firstPort = 40000 + Class181.server.id;
				Class181.server.secondPort = 50000 + Class181.server.id;
			}
			for (int index = 0; (index ^ 0xffffffff) > (Class180.aWorldServerArray2143.length ^ 0xffffffff); index++) {
				if (Class180.aWorldServerArray2143[index].portId == id) {
					Class380.worldFlags = Class180.aWorldServerArray2143[index].flag;
				}
			}
			return true;
		}
```
Non
```
static final boolean method1899(int i, byte b, String string) {
		anInt9341++;
		if (b != 27) {
			anIntArray9345 = null;
		}
		if (Class240.aSignLink2946.aBoolean4005) {
			Class181.aClass197_2155 = new Class197();
			Class181.aClass197_2155.id = i;
			Class181.aClass197_2155.ipadress = string;
			if (Node_Sub38_Sub1.aClass329_10086 != Class240.aClass329_2943) {
				Class181.aClass197_2155.firstPort = 40000 + Class181.aClass197_2155.npcId;
				Class181.aClass197_2155.secondPort = 50000 - -Class181.aClass197_2155.id;
			}
			for (int i_3_ = 0; (i_3_ ^ 0xffffffff) > (Class180.aClass377_Sub1Array2143.length ^ 0xffffffff); i_3_++) {
				if (Class180.aClass377_Sub1Array2143[i_3_].anInt8777 == i) {
					Class380.anInt4877 = Class180.aClass377_Sub1Array2143[i_3_].anInt4673;
				}
			}
			return true;
		}
```

Add
```
if(Settings.SERVER_PORTS) {
				Class181.server.firstPort = Class181.server.secondPort = 1 + Class181.server.id;
			}
```

`Node_Sub38_Sub28.java`

Refactored
```
static final void loginToLobby(String password, String username, byte b) {
		Node_Sub38_Sub23.anInt10347 = -1;
		if(!Settings.LOBBY && Settings.SERVER_PORTS) {
			Class181.server.firstPort = Class181.server.secondPort = 1 + Class181.server.id;
		}
		Class320_Sub23.loginConnection = (Settings.LOBBY) ? Class218.lobbyConnection : Class218.serverConnection;
		Class159.loginType = (Settings.LOBBY) ? 1 : 2;
		Class129.method1556(false, username, true, false, password);
	}
```
Not
```
static final void loginToLobby(String password, String username, byte b) {
		Node_Sub38_Sub23.anInt10347 = -1;
		//makes it use world stream
		Class320_Sub23.aClass123_8432 = Class218.aClass123_2566;//Class218.aClass123_2560;
		Class159.loginType = 2; //1;
		Class129.method1556(false, username, true, false, password);
	}
```
Non
```
if(!Settings.LOBBY && Settings.SERVER_PORTS) {
			Class181.server.firstPort = Class181.server.secondPort = 1 + Class181.server.id;
		}
```

`Class197.java`

Refactored
```
final SignlinkRequest openSocket(byte b, SignLink signlink, int port) {
		openSocketCallCount++;
		if (b > -18) {
			ipAddress = null;
		}

		if(port == -1 || !Settings.SERVER_PORTS) {
			port = !useFirstPort ? firstPort : secondPort;
		}
		return signlink.openSocket(ipAddress, true, useProxy, port);
	}
```
Non
```
final Class241 method2000(byte b, SignLink signlink) {
		anInt2418++;
		if (b > -18) {
			ipadress = null;
		}
		return signlink.method3629(ipadress, true, aBoolean2414, !aBoolean2420 ? firstPort : secondPort);
	}
```

Add
```
if(port == -1 || !Settings.SERVER_PORTS) {
			port = !useFirstPort ? firstPort : secondPort;
		}
```