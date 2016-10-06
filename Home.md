Welcome to the 499_AndroidApp-master_Worked wiki!

### Week 1
So the values arraylist store the device name by default? Or Should we keep a local database of the device name previously connected(which means that it's the patient's bottle) So that the user don't have to reconnect every time he logs in. Or We could simply connect those detected on the list? However, the device shown on the list may not be the pill bottle we want:

What we have now:
      Connect multiple bottles by clicking the button "AutoButton"

What To Achieve:

Implement all the things in Background Service 

The Logic: 

Connect--Query the data--Update the database--Disconnect--wait for some time--connect those bottles that hasn't been connected in X time.

The Problem and things to consider: 

1. How to identify that the device name detected is the pill bottle and it is the patient's own bottle
2. Detect and connect automatically and remains connected or connect and check , and query data for a period of time. 
3. Only connect to the bottle which has not been connected longer than a certain minutes. 

        AutoPhoto = (Button) findViewById(R.id.autobutton);
        AutoPhoto.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                for (int i = 0; i < values.size(); i++) {
                    mCurrentDeviceName = values.get(i);
                    if(mDeviceList.findDeviceWithName(mCurrentDeviceName) != null) {

                        showToast("work at here", Toast.LENGTH_SHORT);

                        if (!mConnecting) {
                            mConnecting = true;

                            stopScan();
                            Log.d(TAG, "Connecting to BLE device " + mCurrentDeviceName);
                            mZentriOSBLEManager.connect(mCurrentDeviceName);
                            Log.d(TAG,"dfasfasdfasdfasdfasdfadsfdsafa" + mCurrentDeviceName);


                            mHandler.postDelayed(mConnectTimeoutTask, CONNECT_TIMEOUT_MS);
                        }
                    }
                }


            }
        });