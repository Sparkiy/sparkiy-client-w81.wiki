### Calling Lua functions generic function
(http://www.lua.org/pil/25.3.html)[http://www.lua.org/pil/25.3.html]

### Loading *.png and other formats to the texture for DX rendering

    public static Texture2D FromImage(BitmapImage image, GraphicsDevice device)
    {
        WriteableBitmap bitmap = new WriteableBitmap(image);
    
        return FromImageData(bitmap.Pixels, bitmap.PixelWidth, 
                                bitmap.PixelHeight, device);
    }
    
    public static Texture2D FromImageData(int[] data, int width, int height, GraphicsDevice device)
    {
        Texture2D texture = Texture2D.New(device, width, height,
                                        PixelFormat.B8G8R8A8.UNorm);
    
        texture.SetData<int>(data);
    
        return texture;
    }

[Source](http://stackoverflow.com/questions/17682622/sharpdx-load-a-texture-in-windows-phone-8)

        string assetPath = Package.Current.InstalledLocation.Path + "/Assets/sparkiy.png";

			await CoreWindow.GetForCurrentThread().Dispatcher.RunAsync(CoreDispatcherPriority.Normal, async () =>
			{
				using (MemoryStream sourceStream = new MemoryStream(NativeFile.ReadAllBytes(assetPath)))
				{
					Windows.Graphics.Imaging.BitmapDecoder decoder = await Windows.Graphics.Imaging.BitmapDecoder.CreateAsync(sourceStream.AsRandomAccessStream());
					BitmapFrame bitmap = await decoder.GetFrameAsync(0);
					PixelDataProvider dataProvider = await bitmap.GetPixelDataAsync(BitmapPixelFormat.Bgra8,
					BitmapAlphaMode.Premultiplied,
					new BitmapTransform(),
					ExifOrientationMode.IgnoreExifOrientation,
					ColorManagementMode.DoNotColorManage);
					byte[] pixelData = dataProvider.DetachPixelData();

					using (DataStream dataStream = new DataStream(pixelData.Length, true, true))
					{
						dataStream.WriteRange<byte>(pixelData);

						dataStream.Seek(0, SeekOrigin.Begin);

						DataRectangle dataRectangle = new DataRectangle(dataStream.DataPointer, (int)(bitmap.PixelWidth * 4));

						this.texture = new Texture2D(this.context.D3DDevice, new Texture2DDescription()
						{
							Format = SharpDX.DXGI.Format.B8G8R8A8_UNorm,
							Width = (int)bitmap.PixelWidth,
							Height = (int)bitmap.PixelHeight,
							ArraySize = 1,
							MipLevels = 1,
							BindFlags = BindFlags.ShaderResource,
							Usage = ResourceUsage.Default,
							CpuAccessFlags = CpuAccessFlags.None,
							OptionFlags = ResourceOptionFlags.None,
							SampleDescription = new SharpDX.DXGI.SampleDescription(1, 0)
						}, dataRectangle);

						this.textureView = new ShaderResourceView(this.context.D3DDevice, this.texture);
					}
				}
			});