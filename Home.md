--aws.py
# -*- coding: utf-8 -*-
"""
Created on Thu May  15, 19:58:25 2019

@author: Sunil Manocha
"""

import hvac
from s3fs.core import S3FileSystem
import pandas as pd

## This class deals with AWS buckets and help in downloading csv files into data frame

class aws:
    # credentials are the AWS credential dictionary having following key values vault_url, vault_token, role_id, sts_role
    # vault_token if already generated can be used otherwise it will be created on run time, no need to set that.

	# User can put default values
    __vault_url = ''
    __role_id = ''
    __sts_role = ''
    __vault_token = None
    __aws_creds = None
    __expirtationTime = None


    def __get_aws_credentials(self):
        if self.__vault_token is None:
            vault_client = hvac.Client(url=self.__vault_url)
        else:
            vault_client = hvac.Client(url=self.__vault_url, token=self.__vault_token)

        vault_client.auth_approle(self.__role_id)

        assert vault_client.is_authenticated()

        data = vault_client.write('aws/sts/{}'.format(self.__sts_role))['data']
        self.__aws_creds = data

    def __init__(self,credentials=None):
        if credentials is not None: # override the values
            if type(credentials) is not dict:
                raise "Please pass dictionary as an argument with following keys to be overriden values vault_url, vault_token, role_id, sts_role";

            # override value uri
            if 'vault_url' in credentials.keys():
                self.__vault_url = credentials['vault_url']

            # override value token
            if 'vault_token' in credentials.keys():
                self.__vault_token = credentials['vault_token']

           # override role id
            if 'role_id' in credentials.keys():
                self.__role_id = credentials['role_id']

            # override sts role

            if 'sts_role' in credentials.keys():
                self.__sts_role = credentials['sts_role']

        # get user auhtenticated and store the session
        self.__get_aws_credentials()
        self.__s3FileSystem = S3FileSystem(anon=False,key=self.__aws_creds['access_key'],secret=self.__aws_creds['secret_key'],token=self.__aws_creds['security_token'])



    def printCredenetials(self):
        newline = '\n'
        print(f"key={self.__aws_creds['access_key']}{newline}aws_secret_access_key={self.__aws_creds['secret_key']}{newline}aws_session_token={self.__aws_creds['security_token']}")



    def downloadFile(self,bucketName,sourcePath,downloadPath):
        pass


    def downloadData(self,path,compressionType,bucketName=None):
        try:

            if(bucketName==None):
                df = pd.read_csv(self.__s3FileSystem.open(path,
                                 mode='rb'), sep=",", compression=compressionType)
            else:
                dirPath = '{}/{}'.format(bucketName, path)
                df = pd.read_csv(self.__s3FileSystem.open(dirPath,
                                 mode='rb'), sep=",", compression=compressionType)
        except Exception as e:
            #print(e)
            return(None)
        ## returns the dataframe
        return df

    ## returns the subdirectory/files under the path
    def list(self,path,bucketName=None):
        if(bucketName==None):
            listofDir = self.__s3FileSystem.ls(path)
            ## returns the list of child folders/files
            return listofDir
        else:
            dirPath = '{}/{}'.format(bucketName, path)
            listofDir = self.__s3FileSystem.ls(dirPath)
            ## returns the list of child folders/files
            return listofDir

--turbodb
# -*- coding: utf-8 -*-
"""
Created on Tue May  15 13:54:51 2019

@author: Sunil Manocha
"""

import pandas as pd
import turbodbc
import numpy.ma as ma
import time


class turboDb:

    def __init__(self,server,dbName,isTrustedConnection,userName,password):
        super().__init__()
        self.__server = server
        self.__dbName = dbName
        self.__isTrustedConnection = isTrustedConnection
        self.__userName = userName
        self.__password = password
        self.__initialise()

    def __initialise(self):
        """Connect to a specified db."""
        self.__connection = turbodbc.connect(
                                driver="ODBC Driver 13 for SQL Server",# Change this for driver
                                server=self.__server,
                                database=self.__dbName,
                                trusted_connection='yes'
                              )

    def persist(self, df, tableName,schemaName='dbo'):

        """Load data using pandas."""
        start = time.time()
        # preparing columns
        columns = '('
        columns += ', '.join(df.columns)
        columns += ')'

        # preparing value place holders
        val_place_holder = ['?' for col in df.columns]
        sql_val = '('
        sql_val += ', '.join(val_place_holder)
        sql_val += ')'

        # writing sql query for turbodbc
        sql = f"""
        INSERT INTO {self.__dbName}.{schemaName}.{tableName} {columns}
        VALUES {sql_val}
        """

        # writing array of values for turbodbc

        values_df = [ma.MaskedArray(df[col].values, mask=pd.isnull(df[col].values)) for col in df.columns]

        # inserts data, for real
        with self.__connection.cursor() as cursor:
            try:
                cursor.executemanycolumns(sql, values_df)
                self.__connection.commit()
            except Exception as e:
                self.__connection.rollback()
                print('something went wrong')
                return False,e

        stop = time.time() - start
        return True,f'finished committing {df.shape[0]} records in {stop} seconds'


    def executeQuery(self,sql):
        start = time.time()
        try:
            cursor = self.__connection.cursor()
            self.__connection.commit()
            cursor.execute(sql)
        except Exception as e:
                self.__connection.rollback()
                print('something went wrong')
                return(e)
        stop = time.time() - start
        return f'finished executing {sql}  in {stop} seconds'

-- sqlalchemy

# -*- coding: utf-8 -*-
"""
Created on Tue May  15 19:54:51 2019

@author: Sunil Manocha
"""

import sqlalchemy
import pandas as pd
import numpy as np
import time

class sqlalchemyDb:

    def __init__(self,server,dbName,isTrustedConnection,userName,password):
        super().__init__()
        self.__server = server
        self.__dbName = dbName
        self.__isTrustedConnection = isTrustedConnection
        self.__userName = userName
        self.__password = password
        self.__initialise()

    def __initialise(self):
        """Connect to a specified db."""
        self.__engine = sqlalchemy.create_engine(
            'mssql+pymssql://{0}:{1}@{2}/{3}'.format(
                '', '',
                self.__server, self.__dbName
                )
            )

    def persist(self, df, tableName,schemaName='dbo'):
        """Load data using pandas."""
        start = time.time()
        df.to_sql(tableName, con=self.__engine,schema=schemaName, index=False, if_exists='append') # Append the data to existing table
        stop = time.time() - start
        return print(f'finished committing {df.shape[0]} records in {stop} seconds')




# -*- coding: utf-8 -*-
"""
Created on Fri May 16 18:31:11 2019

@author: Sunil Manocha
"""
import turboDb
import sqlalchemyDb
from aws import aws
#import pandas

def main():
   awsCredentials = {'VaultUrl':'',
                     'role_id' : '',
                    'sts_role' : ''}
   awsInstance = aws(awsCredentials)
   awsInstance.printCredenetials()
   source_path= '<BucketName>/test.xz'
   # Read the compressed csv into data frame
   df = awsInstance.downloadData(source_path,"xz")
   print(df)

   tableName = ''

   # persist using sqlalchemydb, we are connecting using windows authentication
   sqlDb = sqlalchemyDb('','',True,'','')
   result = sqlDb.persist(df,tableName,'dbo')
   print(result)

   # persist using turbodb
   tDb = turboDb('','',True,'','')
   status,result = tDb.persist(df,tableName,'dbo')
   print(result)


if __name__ == "__main__":
    main()


--Cleanup

def transformAndCleanData(df):
    df.columns = df.columns.str.strip()  # remove white spaces around column names
    df.columns = df.columns.str.replace(' ', '_')
    df.rename({'Market_Area_(Country_level)': 'market_area_country_level'}, axis='columns', inplace=True)
    df = df.replace('', np.nan)  # map nans, to drop NAs rows and columns later
    df = df.dropna(how='all', axis=0)  # remove rows containing only NAs
    df = df.dropna(how='all', axis=1)  # remove columns containing only NAs

    df['value_date'] = df['value_date'].astype('datetime64[ns]')
    df['data_category'] = df['data_category'].astype('|S80')
    df['ISIN'] = df['ISIN'].astype('|S12')
    df['SEDOL'] = df['SEDOL'].astype('|S7')

    if('CUSIP' in df.columns.values and df['CUSIP'].values.any()):
        df['CUSIP'] = df['CUSIP'].astype('str')
        df['CUSIP'] = df['CUSIP'].astype('|S12')


