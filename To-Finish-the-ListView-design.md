 The code already implement the function, but I need to test it. And whether it should be in database.

    private void initialiseListviewListener(ListView listView)
    {
        listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> parent, View view,
                                    int position, long id) {
                mCurrentDeviceName = mDeviceList.get(position);
                values.add(mCurrentDeviceName);
                newadapter.notifyDataSetChanged();
                if (!mConnecting) {
                    mConnecting = true;
                    stopScan();
                    Log.d(TAG, "Connecting to BLE device " + mCurrentDeviceName);
                    mZentriOSBLEManager.connect(mCurrentDeviceName);
                    Log.d(TAG,"dfasfasdfasdfasdfasdfadsfdsafa" + mCurrentDeviceName);
                    showConnectingDialog(view.getContext());
                    mHandler.postDelayed(mConnectTimeoutTask, CONNECT_TIMEOUT_MS);
                }
            }
        });
    }