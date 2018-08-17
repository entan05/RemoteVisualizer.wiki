[C#]TCP通信 - 受信
====

このページではC#でのTCP通信(Server側)受信サンプルについて記載する。

# 画面レイアウト

<details>

<summary>レイアウトコード</summary>

```cs
namespace TcpServerTest
{
    partial class ReceiveTestForm
    {
        /// <summary>
        /// Required designer variable.
        /// </summary>
        private System.ComponentModel.IContainer components = null;

        /// <summary>
        /// Clean up any resources being used.
        /// </summary>
        /// <param name="disposing">true if managed resources should be disposed; otherwise, false.</param>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows Form Designer generated code

        /// <summary>
        /// Required method for Designer support - do not modify
        /// the contents of this method with the code editor.
        /// </summary>
        private void InitializeComponent()
        {
            this.tableLayoutPanel1 = new System.Windows.Forms.TableLayoutPanel();
            this.hostIpAddress = new System.Windows.Forms.Label();
            this.tb_receiveBox = new System.Windows.Forms.TextBox();
            this.tableLayoutPanel1.SuspendLayout();
            this.SuspendLayout();
            // 
            // tableLayoutPanel1
            // 
            this.tableLayoutPanel1.ColumnCount = 1;
            this.tableLayoutPanel1.ColumnStyles.Add(new System.Windows.Forms.ColumnStyle());
            this.tableLayoutPanel1.ColumnStyles.Add(new System.Windows.Forms.ColumnStyle(System.Windows.Forms.SizeType.Absolute, 20F));
            this.tableLayoutPanel1.Controls.Add(this.hostIpAddress, 0, 0);
            this.tableLayoutPanel1.Controls.Add(this.tb_receiveBox, 0, 1);
            this.tableLayoutPanel1.Dock = System.Windows.Forms.DockStyle.Fill;
            this.tableLayoutPanel1.Location = new System.Drawing.Point(0, 0);
            this.tableLayoutPanel1.Name = "tableLayoutPanel1";
            this.tableLayoutPanel1.RowCount = 2;
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle(System.Windows.Forms.SizeType.Absolute, 20F));
            this.tableLayoutPanel1.RowStyles.Add(new System.Windows.Forms.RowStyle());
            this.tableLayoutPanel1.Size = new System.Drawing.Size(277, 228);
            this.tableLayoutPanel1.TabIndex = 0;
            // 
            // hostIpAddress
            // 
            this.hostIpAddress.Anchor = System.Windows.Forms.AnchorStyles.Left;
            this.hostIpAddress.AutoSize = true;
            this.hostIpAddress.Location = new System.Drawing.Point(3, 4);
            this.hostIpAddress.Name = "hostIpAddress";
            this.hostIpAddress.Size = new System.Drawing.Size(192, 12);
            this.hostIpAddress.TabIndex = 0;
            this.hostIpAddress.Text = "IPAddress : ---.---.-.--- Port : ----";
            // 
            // tb_receiveBox
            // 
            this.tb_receiveBox.Dock = System.Windows.Forms.DockStyle.Fill;
            this.tb_receiveBox.Location = new System.Drawing.Point(3, 23);
            this.tb_receiveBox.Multiline = true;
            this.tb_receiveBox.Name = "tb_receiveBox";
            this.tb_receiveBox.ReadOnly = true;
            this.tb_receiveBox.ScrollBars = System.Windows.Forms.ScrollBars.Both;
            this.tb_receiveBox.Size = new System.Drawing.Size(271, 202);
            this.tb_receiveBox.TabIndex = 1;
            // 
            // ReceiveTestForm
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 12F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(277, 228);
            this.Controls.Add(this.tableLayoutPanel1);
            this.Name = "ReceiveTestForm";
            this.Text = "ReceiveTestForm";
            this.FormClosed += new System.Windows.Forms.FormClosedEventHandler(this.ReceiveTestForm_FormClosed);
            this.tableLayoutPanel1.ResumeLayout(false);
            this.tableLayoutPanel1.PerformLayout();
            this.ResumeLayout(false);

        }

        #endregion

        private System.Windows.Forms.TableLayoutPanel tableLayoutPanel1;
        private System.Windows.Forms.Label hostIpAddress;
        private System.Windows.Forms.TextBox tb_receiveBox;

        private System.Net.IPAddress m_ipAddress = null;
        private System.Net.Sockets.TcpClient m_tcpClient = null;
        private bool m_isClosed = false;
    }
}
```

</details>

![画面](./img/TI_CS_TcpReceive_image01.png)

# サンプルコード

```cs
using System;
using System.IO;
using System.Net;
using System.Net.Sockets;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace TcpServerTest
{
    public partial class ReceiveTestForm : Form
    {
        public ReceiveTestForm()
        {
            InitializeComponent();

            // ホスト名取得
            string hostName = Dns.GetHostName();
            // ホスト名からIPアドレスを取得
            IPAddress[] addresses = Dns.GetHostAddresses(hostName);

            // portは固定
            int port = 8888;

            string checkAddress = string.Empty;
            foreach (IPAddress address in addresses)
            {
                checkAddress = address.ToString();

                // IPv4でlocalhostでないアドレスなら取得
                if (checkAddress.IndexOf('.') > 0 && !checkAddress.StartsWith("127.", StringComparison.CurrentCultureIgnoreCase))
                {
                    m_ipAddress = address;
                    break;
                }
            }

            // IPアドレス取得失敗
            if (null == m_ipAddress)
            {
                return;
            }
            // 取得成功
            else
            {
                hostIpAddress.Text = "IPAddress : " + m_ipAddress.ToString() + " Port : " + port.ToString();
            }

            Task task = new Task(() =>
            {
                // 接続待ちを開始
                TcpListener tcpListener = new TcpListener(m_ipAddress, port);
                tcpListener.Start(0);

                // 接続要求受け入れ
                m_tcpClient = tcpListener.AcceptTcpClient();

                if (m_tcpClient.Connected)
                {
                    tcpListener.Stop();

                    // 受信stream
                    NetworkStream networkStream = m_tcpClient.GetStream();
                    StreamReader streamReader = new StreamReader(networkStream, Encoding.UTF8);

                    // 受信処理
                    string str = string.Empty;
                    do
                    {
                        if(m_isClosed)
                        {
                            break;
                        }
                        str = streamReader.ReadLine();
                        if (null == str)
                        {
                            break;
                        }
                        Invoke((Action)(() =>
                        {
                            tb_receiveBox.Text += str + "\r\n";
                            tb_receiveBox.ScrollToCaret();
                        }));
                    } while (!str.Equals(""));
                }
            });
            task.Start();
        }

        private void ReceiveTestForm_FormClosed(object sender, FormClosedEventArgs e)
        {
            if (null != m_tcpClient)
            {
                m_isClosed = true;
                m_tcpClient.Close();
            }
        }
    }
}
```

# 参考

* [TCPクライアント・サーバープログラムを作成する](https://dobon.net/vb/dotnet/internet/tcpclientserver.html)
* [C#でTCPサーバを作ってみる](http://blog.code-life.net/blog/2012/03/12/tcp-server-c-sharp/)
* [[C#] 自身のIPアドレス](https://qiita.com/mizu-kazu/items/39835515ebd983550aae)