<img src='https://github.com/abhisheksrocks/async_button/blob/main/doc/gif/example_download_btn.gif?raw=true' width=100%>

In the above example:

- There is **1** loading style - ('Connecting...', 'Downloaded: \<number\>%', 'Downloaded: 100%') are all part of a single entity <br>
(Note that all these are not actually part of button, but are actually handled by a different widget. This widget also handles the download progress background)
- There is **1** failure styles - 'Error Occurred!'
- There is **1** success style - 'Completed!'
- There are **3** idle styles - 'Download', 'Download Again?', 'Retry Download'
- In the code, there is **1** loading fallback styles as well

> In this example we are using package 'flutter_cache_manager' to download file

```dart
AsyncBtnStatesController btnController = AsyncBtnStatesController();

// We will use this global key to show download progress underlay/background
final GlobalKey buttonKey = GlobalKey();

AsyncOutlinedBtn(
  key: buttonKey,
  asyncBtnStatesController: btnController,

  // We are setting this to false, as we are resetting
  // the idle state based on Download success or not, and
  // not simply moving to default state
  switchBackAfterCompletion: false,
  onPressed: () async {
    try {
      // For testing purpose, clearing the cache before download
      await DefaultCacheManager().emptyCache();

      final downloadStream = DefaultCacheManager()
          .getFileStream(
            // This file's size is ~ 900 KB
            'https://www.sampledocs.in/DownloadFiles/SampleFile?filename=SampleDocs-SampleXLSFile&ext=xls',

            // Use this if you want to test failing download
            // 'https://invalid.url',
            withProgress: true,
          )
          .asBroadcastStream();
      btnController.update(
        AsyncBtnState.loading,
        data: downloadStream,
      );
      await downloadStream.last;

      // Waiting a sec before moving to success, so that user
      // could see that the file has download 100%
      await Future.delayed(const Duration(seconds: 1));
      btnController.update(AsyncBtnState.success);

      // Instead of using argument [switchBackAfterCompletion],
      // we are manually waiting for 2 seconds
      // (for a better user experience)
      await Future.delayed(const Duration(seconds: 2));
      btnController.update(
        AsyncBtnState.idle,
        data: 'Download Again?',
      );
    } catch (_) {
      btnController.update(AsyncBtnState.failure);

      // Instead of using argument [switchBackAfterCompletion],
      // we are manually waiting for 2 seconds
      // (for a better user experience)
      await Future.delayed(const Duration(seconds: 2));
      btnController.update(
        AsyncBtnState.idle,
        data: 'Retry Download',
      );
    }
  },
  loadingStyle: AsyncBtnStateStyle(
    style: OutlinedButton.styleFrom(
      backgroundColor: const Color(0xFFC4D8F6),
      foregroundColor: const Color(0xFF006bff),
    ),
    widget: const Text('Downloading...'),
  ),
  loadingStyleBuilder: (data) {
    if (data is Stream<FileResponse>) {
      return AsyncBtnStateStyle(
        widget: NewDownloadStream(
          downloadInfo: data,
          buttonKey: buttonKey,
        ),
      );
    }
    return null;
  },
  successStyle: AsyncBtnStateStyle(
    style: OutlinedButton.styleFrom(
      backgroundColor: Colors.green,
    ),
    widget: const Text('Completed!'),
  ),
  failureStyle: AsyncBtnStateStyle(
    style: OutlinedButton.styleFrom(
      backgroundColor: Colors.red,
    ),
    widget: const Text('Error Occurred!'),
  ),
  styleBuilder: (data) {
    if (data is String) {
      return AsyncBtnStateStyle(
        widget: Text(data),
      );
    }
    return null;
  },
  style: OutlinedButton.styleFrom(
    padding: const EdgeInsets.all(16),
    backgroundColor: const Color(0xFF006bff),
    foregroundColor: Colors.white,
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(100),
      side: BorderSide.none,
    ),
    textStyle: const TextStyle(
      fontSize: 20,
    ),
  ),
  child: const Text('Download'),
);
```

As you can see from the loadingStyleBuilder, we are using a different widget [NewDownloadStream] to handle download status. Let's see how can we implement that.

```dart
class NewDownloadStream extends StatefulWidget {
  const NewDownloadStream({
    Key? key,
    required this.downloadInfo,
    required this.buttonKey,
  }) : super(key: key);

  final Stream<FileResponse> downloadInfo;
  final GlobalKey buttonKey;

  @override
  State<NewDownloadStream> createState() => _NewDownloadStreamState();
}

class _NewDownloadStreamState extends State<NewDownloadStream> {

  // Some default value initially
  Tween<double> downloadProgressTween = Tween(
    begin: 0,
    end: 0,
  );

  // To easily listen to events and dispose
  StreamSubscription<FileResponse>? streamSubscription;

  // The actual stream data is kept here
  FileResponse? downData;

  // This will hold the most recent UI (not actual) seen value
  double toSet = 0;

  @override
  void initState() {
    streamSubscription = widget.downloadInfo.listen((event) {
      setState(() {
        downData = event;
        if (event is DownloadProgress) {
          downloadProgressTween = Tween(
            begin: toSet,
            end: event.progress ?? toSet,
          );
        }
      });
    });
    super.initState();
  }

  @override
  void dispose() {
    streamSubscription?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Stack(
      alignment: Alignment.center,
      children: [
        TweenAnimationBuilder<double>(
          tween: downloadProgressTween,
          duration: const Duration(milliseconds: 500),
          curve: Curves.ease,
          builder: (context, value, child) {
            // This will help us setup the next tween
            toSet = value;

            return CustomPaint(
              painter: DownloadProgressPainter(
                progress: value,
                buttonKey: widget.buttonKey,
              ),
            );
          },
        ),
        (() {
          final data = downData;
          if (data is DownloadProgress) {
            return Row(
              mainAxisSize: MainAxisSize.min,
              children: [
                const SizedBox.square(
                  dimension: 24,
                  child: CircularProgressIndicator.adaptive(
                    backgroundColor: Color(0xFF006bff),
                  ),
                ),
                const SizedBox(
                  width: 4,
                ),
                Text(
                    "Downloaded: ${((data.progress ?? 0) * 100).toStringAsFixed(1)}%"),
              ],
            );
          }
          if (data is FileInfo) {
            return Stack(
              alignment: Alignment.center,
              children: [
                CustomPaint(
                  painter: DownloadProgressPainter(
                    buttonKey: widget.buttonKey,
                    progress: 1,
                  ),
                ),
                const Text("Downloaded: 100%"),
              ],
            );
          }
          if (data == null) {
            return const Text('Connecting...');
          }
          return const Text('Unknown Status');
        })(),
      ],
    );
  }
}
```

Now to show the download progress background, we are making use of CustomPainter class. Let's see how.

```dart
class DownloadProgressPainter extends CustomPainter {
  const DownloadProgressPainter({
    required this.progress,
    required this.buttonKey,
  });

  final double progress;
  final GlobalKey buttonKey;

  @override
  void paint(Canvas canvas, Size size) {
    // Using the [buttonKey] to get the runtime size of the parent [AsyncOutlinedBtn] button
    final buttonSize = buttonKey.currentContext?.size;

    if (buttonSize == null) return;

    canvas.clipRRect(
      RRect.fromRectAndRadius(
        Rect.fromCenter(
          center: Offset.zero,
          width: buttonSize.width,
          height: buttonSize.height,
        ),

        // This radius is same as button border raius.
        // If you prefer, you can pass down this value from the main button.
        const Radius.circular(100),
      ),
    );
    canvas.drawRect(
      Rect.fromLTWH(
        // Top left
        -buttonSize.width / 2,
        -buttonSize.height / 2,

        // if progress = 0.5, background will take 50% of button size
        buttonSize.width * progress,
        buttonSize.height,
      ),
      Paint()..color = const Color(0x2a006bff),
    );
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => true;
}
```