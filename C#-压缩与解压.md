在C#中包含着 using System.IO.Compression;ZipArchive 类库提供自带的解压方式。

 static public void Compress(string path, string sourceFilePath, string[] filename)

        {

            try

            {

                if (File.Exists(sourceFilePath))

                    System.IO.File.Delete(sourceFilePath);

                ZipArchive zipArchive = ZipFile.Open(sourceFilePath, ZipArchiveMode.Create);

                foreach (var item in filename)
                {
                    zipArchive.CreateEntryFromFile(Path.Combine(path, item), item);
                }

                zipArchive.Dispose();
            }
            catch (Exception ex)
            {
                locallog.Error("500", string.Format("CompressSingle is failed sourceFilePath:{0}", sourceFilePath));
                throw ex;
            }

        }

解压：
 static public void DeCompress(string zipPath, string targetPath)

        {

            try

            {

                ZipFile.ExtractToDirectory(zipPath, targetPath);

            }
            catch (Exception ex)
            {
                locallog.Error("500", string.Format("DeCompressMulti is failed zipPath:{0},targetPath:{1}", targetPath, targetPath));
                //throw ex;
            }

        }
